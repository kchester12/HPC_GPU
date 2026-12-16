---
title: "Ansible or Temporal? Running a 200-Rack GB200 Firmware Campaign"
date: 2026-12-16
tags: [Automation, GPU, Operations, Security]
summary: "A security firmware bundle has to reach 14,400 GPUs without stopping training. Why that's a multi-day controlled process rather than a playbook run, and where Ansible and Temporal each fit."
---

*A design scenario, not a report from a production rollout. Tool names and steps are illustrative; follow your vendor's release notes for the real order and commands.*

## The question

When does fleet automation stop being "run the playbook" and start needing a workflow engine?

A firmware campaign across an AI fleet is a good test case, because it has everything that makes a playbook uncomfortable: it runs for days, it waits on people, it has to stop itself when things go wrong, and an auditor will ask about it afterwards.

## The scenario

NVIDIA ships a firmware bundle for BlueField DPUs, ConnectX NICs, and GPUs that fixes a security flaw.

| Constraint | Detail |
|---|---|
| Fleet | 200 GB200 NVL72 racks, 72 GPUs each (14,400 GPUs) |
| Workload | Production training jobs; the fleet can't be drained all at once |
| Order | DPU firmware first, then ConnectX, then GPU; the reboot sequence matters |
| Rollback | Possible only within 7 days of the upgrade |
| Closure | The security team needs evidence that every rack is patched |

An NVL72 rack is one NVLink domain, so the rack is the natural unit of work: drain a rack, patch a rack, prove a rack, return a rack.

## How the campaign runs as a Temporal workflow

Temporal runs workflow code durably: every step's result is written to an event history, so if a worker or server dies, the workflow is replayed from that history and carries on where it left off. Timers, waits for human input, and retries are part of that history, not a process that has to stay alive.

### 1. One workflow per rack, one parent for the campaign

A parent workflow owns the campaign. Each rack gets a child workflow with an ID such as `fw-rack042-bundle-2026.12`. That gives you 200 individually tracked units on one dashboard, and the ID itself prevents the same rack from being started twice for the same bundle.

### 2. Inventory and baseline check

The first activity reads the rack's current hardware and firmware: DPU, NIC, GPU, BMC, and NVLink switch tray versions. If the hardware or the starting firmware doesn't match what the bundle supports, the rack is rejected before anything is touched.

### 3. Drain and wait for a checkpoint

An activity drains the rack in the scheduler. The workflow then waits for running training jobs to checkpoint and exit, polling on a timer for up to 6 hours. That wait survives a worker restart, because the timer lives in Temporal, not in a `sleep` on somebody's server.

### 4. Canary with a concurrency limit

Two racks go first. Across the whole campaign, no more than four racks upgrade at the same time. That limit isn't only about risk: it protects power, cooling, and the management network from a wall of simultaneous reboots and firmware transfers.

### 5. The per-rack sequence

Each step is an activity, run in order:

1. DPU BFB bundle
2. ConnectX firmware
3. GPU firmware
4. BMC firmware
5. Reboot in the vendor's order
6. Health check: DCGM diagnostics
7. NVLink topology verification
8. NCCL test across the rack

The activities still call the tools you already trust: Ansible, Redfish, and NVIDIA's firmware utilities. **Temporal doesn't push firmware. It conducts the campaign.**

### 6. Retry what's transient, stop on what isn't

A BMC timing out is transient: retry with backoff. The wrong bundle for this hardware is not: mark it non-retryable, halt that rack, page a human. The other racks keep going.

### 7. Soak the canary

The two canary racks run real training for 48 hours. A telemetry activity compares them against the fleet baseline: ECC errors, Xid events, thermals, and job failure rate.

### 8. Wait for a human

The hardware lead approves the next phase by sending a signal. If that takes two days, the workflow simply waits two days. No script is running, no laptop has to stay open, no state is held in anyone's head.

### 9. Waves with an automatic halt

The rollout continues in waves of 20 racks, still under the concurrency limit. If the failure rate crosses the threshold (2% in this plan), the campaign halts itself and can start a compensating rollback wave for the racks it just touched, as long as they're inside the 7-day window.

### 10. Crash in the middle of a wave

The Temporal server or a worker dies. On restart, each workflow replays its history and resumes. Racks that finished are not touched again: their completed steps are in the history, and the workflow ID (rack + bundle version) stops a duplicate from starting.

### 11. Audit for free

Every rack's history already holds the version before and after, who approved, every retry and failure, and timestamps for each step. The compliance report that closes the security advisory is a query, not a week of reconciling spreadsheets.

## Why Ansible alone breaks here

Picture the same campaign driven by playbook runs:

- **Monday:** run the playbook against the two canary racks.
- **Monday to Wednesday:** wait 48 hours for the soak. The laptop closes. State lives in a spreadsheet.
- **Wednesday:** rerun for wave 1. Which racks finished? Which were approved? Which failed transiently and need another try? Someone works it out by hand.

What goes wrong is predictable: racks patched twice or missed, no automatic halt across waves, no fleet-wide concurrency limit across separate runs, and an audit trail rebuilt after the fact from logs and memory.

None of that is Ansible doing its job badly. Ansible is very good at *"make these hosts look like this, now."* A campaign is a different shape of problem.

## Why Temporal fits

The campaign is long-running, has human gates and timers, needs concurrency limits across racks, retries, crash recovery, and an audit trail. Those are exactly the things a durable workflow engine provides, and exactly the things you'd otherwise hand-build around cron, a database table, and good intentions.

## A sketch of the shape

Illustrative only, using Temporal's Python SDK. All side effects happen in activities, which is the rule that makes replay safe.

```python
@workflow.defn
class RackUpgrade:
    @workflow.run
    async def run(self, rack: str, bundle: str) -> dict:
        retry = RetryPolicy(maximum_attempts=5,
                            non_retryable_error_types=["WrongBundle", "BaselineMismatch"])
        opts = dict(start_to_close_timeout=timedelta(minutes=45), retry_policy=retry)

        await workflow.execute_activity(inventory_and_verify, args=[rack, bundle], **opts)
        await workflow.execute_activity(drain_rack, rack, **opts)

        # Wait up to 6 hours for jobs to checkpoint; each sleep is a durable timer.
        for _ in range(72):
            if await workflow.execute_activity(rack_is_idle, rack, **opts):
                break
            await asyncio.sleep(300)
        else:
            raise ApplicationError("Rack did not drain in 6h", non_retryable=True)

        for step in (flash_dpu_bfb, flash_connectx, flash_gpu, flash_bmc,
                     reboot_in_order, dcgm_diag, verify_nvlink_topology, nccl_test):
            await workflow.execute_activity(step, args=[rack, bundle], **opts)

        return await workflow.execute_activity(collect_versions, rack, **opts)


@workflow.defn
class FirmwareCampaign:
    def __init__(self):
        self.approved = False

    @workflow.signal
    def approve(self, approver: str):
        self.approved = True
        self.approver = approver

    @workflow.run
    async def run(self, plan: dict):
        slots = asyncio.Semaphore(4)   # max racks upgrading fleet-wide

        async def one(rack):
            async with slots:
                return await workflow.execute_child_workflow(
                    RackUpgrade.run, args=[rack, plan["bundle"]],
                    id=f"fw-{rack}-{plan['bundle']}")

        await asyncio.gather(*(one(r) for r in plan["canary"]))
        await asyncio.sleep(48 * 3600)                   # soak
        await workflow.execute_activity(check_soak_telemetry, plan["canary"],
                                        start_to_close_timeout=timedelta(minutes=30))
        await workflow.wait_condition(lambda: self.approved)

        for wave in plan["waves"]:                       # 20 racks each
            results = await asyncio.gather(*(one(r) for r in wave),
                                           return_exceptions=True)
            if failure_rate(results) > plan["halt_threshold"]:
                await rollback_wave(wave)                # compensation
                raise ApplicationError("Halted: failure threshold exceeded")
```

## Things the design still has to get right

Temporal makes the campaign durable. It doesn't make it correct by itself.

- **Activities run at least once.** If a worker dies mid-flash, the activity runs again. Each firmware activity has to read the current version first and skip if the device is already at the target. The workflow ID stops duplicate racks; only the activity can stop a duplicate flash.
- **Long waits belong in the workflow, not the activity.** A 6-hour drain wait is a loop of short checks and durable timers, not one activity that blocks for 6 hours.
- **A percentage threshold needs a big enough denominator.** In a 20-rack wave, 2% is 0.4 of a rack, so in practice any single failure halts the wave. That may be what you want; decide it on purpose, or measure the rate across all racks touched so far.
- **The rollback window is a deadline, so make it one.** Start a timer when a rack is upgraded and alert well before day 7. Also confirm the vendor actually supports downgrade for a security fix; some firmware blocks rollback below a fixed version.
- **Don't forget the parts that aren't on the list.** An NVL72 rack also has NVLink switch trays, power shelves, and management controllers. Check the bundle's compatibility matrix for all of them.
- **Temporal is now infrastructure you run.** Its server and database (or Temporal Cloud) need monitoring, backups, and upgrades of their own.
- **Ansible isn't standing still either.** Ansible Automation Platform and AWX have workflow templates with approval nodes, which cover simple gated rollouts. Where they get thin is per-rack durable state, fleet-wide concurrency across separate runs, compensation, and replay after a crash.

## Recommendation

| Situation | Tool |
|---|---|
| Patch one rack, or one batch, tonight | Ansible alone |
| Repeatable config on hosts that should look the same | Ansible alone |
| Days-long rollout with canary, soak, approval, waves, halt rules, and audit | Temporal conducting, Ansible/Redfish/vendor tools doing the work |

> A firmware campaign across an AI fleet isn't a playbook run. It's a multi-day controlled process with a canary, a soak, an approval, waves, halt rules, and an audit. That's Temporal territory. A single batch upgrade tonight is Ansible alone.
