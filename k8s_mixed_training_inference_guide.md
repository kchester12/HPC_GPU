# Kubernetes Mixed Training + Inference Starter Guide

**Audience:** Senior HPC administrators transitioning from Slurm, LSF, or Grid Engine  
**Scope:** Laptop lab, single GPU node, and 10-server bare-metal cluster  
**Status:** Planning and learning guide. Validate compatibility, architecture, and vendor quotes before production deployment.

## Section 0: Procurement Requirements

### A. Hardware requirements for a 10-GPU-server bare-metal cluster

**GPU choice** (illustrative 8-GPU configurations):

| GPU | Memory | Best for | Notes |
|---|---|---|---|
| **H100 80GB SXM** | 80 GB HBM3 | Training-heavy, large models, throughput | Native FP8, NVLink, MIG support; approximately 700 W per GPU. |
| **A100 80GB** | 80 GB HBM2e | Balanced workloads, existing codebases | No native FP8; MIG support; potentially lower acquisition cost. |
| **L40S 48GB** | 48 GB GDDR6 | Inference-heavy, cost-sensitive serving | FP8 inference and LoRA; no MIG; approximately 350 W per GPU. |

**Other per-server specifications (planning targets):**

- **CPU:** AMD EPYC 9004/9005 or Intel Xeon; target 64–128+ cores for data loading and preprocessing.
- **RAM:** 1 TB+ per node; consider 1.5–2 TB for large host-side model/data operations. GPU KV cache generally resides in GPU memory, not system RAM.
- **Local scratch:** 7–15 TB NVMe for checkpoints, dataset staging, and container layers. RAID-0 is not resilient; use only for disposable data.
- **Network:** 400 Gbps+ InfiniBand NDR or RoCE v2; consider two NICs per node. NVLink/NVSwitch is highly desirable for tightly coupled multi-GPU training, but requirements depend on the workload and platform.
- **Power/cooling:** An 8× H100 SXM server may draw approximately 8–12 kW; obtain measured vendor maximum and typical draw. Assess facility power, rack PDUs, airflow, and liquid-cooling options.
- **Rack space:** Roughly 4U–8U per GPU server, vendor-dependent; reserve space for networking and serviceability.

### B. Software stack (proposed baseline)

- Ubuntu 24.04 LTS (or a vendor-supported alternative)
- NVIDIA driver, CUDA compatibility, and NVIDIA GPU Operator
- containerd and kubeadm (k3s for a small lab)
- Calico CNI and MetalLB for bare-metal LoadBalancer services
- Kueue for workload admission and quota management
- Volcano for gang scheduling, subject to integration design
- KServe with vLLM for inference serving
- Lustre CSI driver where supported, or NFS for a simpler lab
- DCGM exporter, Prometheus, and Grafana for GPU observability

**Integration note:** Kueue and Volcano are not automatically a complete, compatible stack simply by installing both. Select and test the supported job integration, admission, scheduling, and preemption behavior.

### C. Workload-dependent decisions

| Workload profile | Preferred GPU | Partitioning | Interconnect | Storage emphasis | Notes |
|---|---|---|---|---|---|
| **Training-heavy** | H100 80GB | Full GPUs, limited MIG | NVLink/NVSwitch + 400G+ IB | Local NVMe + high-performance shared filesystem | Prioritize throughput and gang scheduling. |
| **Inference-heavy** | L40S or H100 | MIG where supported; time-slicing where acceptable | PCIe may suffice for smaller models | Shared model store + local cache | Prioritize latency, density, and cost/token. |
| **Mixed** | H100 or A100 | Full GPU and MIG pools where supported | Fast intra- and inter-node fabric | Scratch + shared checkpoints/models | Isolate serving capacity and carefully test training preemption. |

### D. Illustrative cost bands (unverified late-2026 planning assumptions)

| Item | Indicative band |
|---|---:|
| H100 8× GPU server | $250k–$450k |
| A100 8× GPU server | $150k–$280k |
| L40S 8× GPU server | $80k–$150k |
| 10 H100 servers, hardware only | $2.5M–$4.5M |

Budget an additional **15–25% as a preliminary placeholder** for networking and installation, then separately quote racks, power/cooling upgrades, storage, support, and software. These figures are **not validated current market quotes**.

**Procurement action:** Request vendor configurations and quotes for ten 8-GPU systems, dual 400G fabric options, 1.5 TB+ RAM, 10+ TB NVMe, OS/driver support, service contracts, and detailed power/cooling requirements. Compare against actual model sizes, throughput targets, latency SLOs, and training parallelism before selecting a GPU.

```mermaid
flowchart TD
 A[Workload profile?] -->|Training-heavy| B[H100 full GPUs; fast GPU fabric; NVMe and Lustre]
 A -->|Inference-heavy| C[L40S or H100 MIG; serving density]
 A -->|Mixed| D[Full GPU and MIG pools; serving isolation]
 B --> E[Size servers, fabric, power and storage]
 C --> E
 D --> E
 E --> F[Validate software and scheduler integration]
```

## Section 1: Mental Model Shift (Slurm to Kubernetes)

These are **analogies, not one-to-one replacements**.

| Slurm / LSF / Grid Engine concept | Kubernetes concept | Important distinction |
|---|---|---|
| MPI rank | Process inside a container/pod | A pod is not necessarily one MPI rank. |
| Partition / queue | Namespace, quotas, node selectors, Kueue queues | A Deployment is a controller for long-running replicas, not a partition. |
| `sbatch` job | Kubernetes Job or supported batch controller | Admission and gang scheduling may require additional components. |
| Scheduler/controller daemon | Kubernetes control-plane components | StatefulSet is a workload controller, not a replacement for `qmaster`. |
| GPU GRES | `nvidia.com/gpu` extended resource | Exposed by NVIDIA device plugin/operator. |
| Priority/fairshare | PriorityClass, Kueue queues/cohorts | Policies and fairness semantics differ from HPC schedulers. |

```mermaid
flowchart LR
 S1[Slurm batch job] -.-> K1[Kubernetes Job]
 S2[MPI ranks] -.-> K2[Processes in pods]
 S3[Partition and quotas] -.-> K3[Queues, namespaces, quotas and node placement]
 S4[GPU GRES] -.-> K4[nvidia.com/gpu resource]
```

## Section 2: Cluster Setup (Laptop Lab to GPU Box)

### Laptop lab with kind

```bash
kind create cluster --name mixed-lab
kubectl get nodes
```

A normal kind lab is CPU-only; do not expect GPU Operator to expose GPUs without a specifically supported GPU setup.

### Single GPU server with k3s

```bash
curl -sfL https://get.k3s.io | sh -
sudo k3s kubectl get nodes
```

**Security:** Review downloaded installation scripts before running them with elevated privileges. Confirm k3s/container runtime, NVIDIA driver, and GPU Operator compatibility before installation.

```mermaid
flowchart TD
 A[kind CPU-only laptop lab] --> B[k3s GPU server]
 B --> C[Multi-node bare-metal pilot]
 C --> D[Production mixed workloads]
```

## Section 3: GPUs as Resources (NVIDIA GPU Operator)

Example Helm installation (pin a tested chart version in production):

```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update
helm install gpu-operator nvidia/gpu-operator \
  --namespace gpu-operator --create-namespace --wait
```

Example container GPU request:

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

MIG and time-slicing require compatible GPUs and explicit operator/device-plugin configuration. They are not interchangeable isolation models.

## Section 4: Gang Scheduling (Volcano + Kueue)

Illustrative Volcano PodGroup:

```yaml
apiVersion: scheduling.volcano.sh/v1beta1
kind: PodGroup
metadata:
  name: train-pg
spec:
  minMember: 4
  queue: training
```

The corresponding pods/jobs must be configured to use the chosen scheduler and PodGroup. This manifest alone does not enable gang scheduling. Kueue provides admission/quotas when correctly integrated with the job controller.

```mermaid
flowchart TD
 A[Submit workload] --> B[Kueue admission and quota check]
 B -->|Admitted| C[Configured batch controller and gang scheduler]
 C -->|Resources available| D[Running]
 B -->|Pending| E[Wait in queue]
```

## Section 5: Mixed Workload Pattern

- **Serving:** Reserve or prioritize capacity for vLLM/KServe inference, with availability and latency objectives.
- **Training:** Use lower-priority, checkpointable jobs where eviction/restart is acceptable.
- **Density:** Use MIG on supported GPUs or time-slicing only where performance interference is tolerable.
- **Important:** Kueue workload priority does **not**, by itself, guarantee eviction of already-running pods or uninterrupted inference. Validate Kubernetes PriorityClass, preemption policies, admission strategy, and actual reclaim behavior end to end.

Illustrative Kueue workload priority class:

```yaml
apiVersion: kueue.x-k8s.io/v1beta1
kind: WorkloadPriorityClass
metadata:
  name: serving-high
value: 1000
```

```mermaid
sequenceDiagram
 participant S as Serving request
 participant Q as Admission controller
 participant T as Checkpointable training
 S->>Q: Request capacity
 Q->>Q: Evaluate quota and priority
 opt Supported preemption policy permits reclaim
   Q->>T: Request preemption
   T-->>Q: Capacity eventually released
 end
 Q-->>S: Admit when capacity is available
```

## Section 6: Storage (Lustre CSI / NFS + Checkpoint Resume)

- Use shared storage for datasets, model artifacts, and durable checkpoints.
- Use local NVMe for ephemeral caches and scratch.
- Ensure training applications save consistent checkpoints and can resume after pod eviction or node failure.
- Test CSI driver support, mount behavior, throughput, and recovery under node failures.

## Section 7: EDA Angle (Single-GPU Jobs and MIG Density)

- Single-GPU EDA or statistical jobs can request `nvidia.com/gpu: 1`.
- MIG can improve packing for supported GPU models and suitable memory/compute profiles.
- Monitor GPU utilization, memory, throughput, and contention with DCGM exporter and Prometheus.
- Benchmark real applications before assuming MIG improves total throughput.

## Section 8: Bare-Metal 10-GPU-Server Zero-to-Hero Path

**Reference sequence:**

1. Validate OS, firmware, GPU/NIC drivers, time sync, DNS, and storage.
2. Install/configure containerd and Kubernetes prerequisites.
3. Design a resilient control plane; do **not** treat a single control-plane node as production HA.
4. Bootstrap kubeadm, configure CNI, and join GPU workers.
5. Configure MetalLB address pools and routing appropriate to the network.
6. Install and validate NVIDIA GPU Operator and device discovery.
7. Configure Kueue and the chosen gang scheduler with tested integration.
8. Deploy KServe/vLLM with serving isolation, authentication, and observability.
9. Integrate shared storage, checkpoints, and monitoring.
10. Test mixed-workload admission, scheduling, preemption, failure recovery, and performance.

Example **lab-only** control-plane bootstrap (CIDR must match the selected CNI/network design):

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

Follow the generated kubeconfig and `kubeadm join` instructions, then install a version-compatible CNI using its official installation guide.

```mermaid
flowchart TD
 A[OS, firmware and fabric readiness] --> B[containerd and Kubernetes prerequisites]
 B --> C[Control plane and GPU workers]
 C --> D[CNI and bare-metal service networking]
 D --> E[NVIDIA GPU Operator]
 E --> F[Admission and gang scheduling integration]
 F --> G[KServe and vLLM]
 G --> H[Shared storage and GPU observability]
 H --> I[Mixed workload acceptance tests]
```

## Next Steps

1. **Procurement:** Obtain validated hardware quotes and facility sizing.
2. **Lab:** Stand up kind or one supported k3s GPU server.
3. **Pilot:** Test serving alongside checkpointable training on a GPU node.
4. **Scale:** Expand to a multi-node cluster only after verifying isolation, admission, preemption, recovery, and SLOs.

## References

- [k3s installation endpoint](https://get.k3s.io)
- [NVIDIA Helm chart repository](https://helm.ngc.nvidia.com/nvidia)

> **Note:** This is a planning and learning guide that flags architecture assumptions needing validation. It is not a verified bill of materials or production deployment runbook.

Author: Koushik Chaudhuri · [LinkedIn](https://www.linkedin.com/in/koushik-chaudhuri-06211a4)
