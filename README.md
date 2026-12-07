# HPC Runbooks
Study notes and runbooks for Linux HPC and infrastructure operations: job schedulers, GPUs, RDMA fabrics, storage, and the incidents in between.

Scope, stated plainly: the scheduler, OOM, and Ansible notes draw on my day-to-day HPC operations work with LSF, Slurm, and Grid Engine. The NCP-AII study guide and the NCCL, InfiniBand/RoCE, MIG, and NVSwitch pages are study notes built from vendor documentation, not claims of production experience on those systems. Check vendor and scheduler documentation before changing production settings.

**Live site:** https://kchester12.github.io/HPC_GPU/

## Runbooks

| Runbook | What it covers |
|---|---|
| [Deploying munge and slurmd with Ansible](https://kchester12.github.io/HPC_GPU/ansible_munge_slurmd.html) | Pinned munge and Slurm RPMs from a local repo, slurm.conf on NFS, SSH host keys that survive reimages, a reimage runbook, and an Ansible glossary |
| [Kubernetes Mixed Training + Inference Starter Guide](https://kchester12.github.io/HPC_GPU/k8s_mixed_training_inference.html) | Slurm/LSF-to-Kubernetes mental model, procurement requirements for a 10-node GPU cluster, and a lab-to-bare-metal path with GPU Operator, Kueue, Volcano and KServe/vLLM |
| [Onboarding STAR-CCM+ on Slurm and AWS ParallelCluster (slides)](https://kchester12.github.io/HPC_GPU/presentations/starccm-slurm-aws-onboarding-runbook.pdf) | Eight-slide deck on memory sizing, GPU launch, Design Manager pre-allocation and ParallelCluster, with go-live checks ([PowerPoint with speaker notes](presentations/starccm-slurm-aws-onboarding-runbook.pptx)) |
| [Tracing an MPI or Training Job End to End](https://kchester12.github.io/HPC_GPU/tracing_mpi_job_end_to_end.html) | Mapping every rank, network peer, open file, and GPU a job touches from its Slurm job ID, with the [`jobtrace.py`](scripts/jobtrace.py) script |
| [HPC Scheduler Ports and Firewall Reference](https://kchester12.github.io/HPC_GPU/hpc_scheduler_ports.html) | Default ports for Slurm, LSF, Grid Engine, PBS and supporting services, with firewall pitfalls and verification commands |
| [NCP-AII Study Guide: NVIDIA AI Infrastructure Professional](https://kchester12.github.io/HPC_GPU/ncp_aii_study_guide.html) | Step-by-step study tutorial following the NCP-AII exam blueprint, from server bring-up and BCM to cluster verification and troubleshooting |
| [Slurm GPU and RDMA Observability](https://kchester12.github.io/HPC_GPU/slurm_gpu_rdma_observability.html) | Prometheus and Grafana design tying GPU, host, and RoCEv2 metrics to a Slurm Job ID |
| [Slurm GPU Job Tagging Hooks](https://kchester12.github.io/HPC_GPU/slurm_gpu_job_tagging.html) | Non-blocking controller prolog/epilog scripts that post GPU allocation events to a metrics API |
| [Getting Started: Your Monitoring Stack with curl](https://kchester12.github.io/HPC_GPU/curl_getting_started.html) | Gentle step-by-step introduction to health checks, raw metrics, and JSON APIs with curl and jq |
| [Observability APIs with curl: Full Reference](https://kchester12.github.io/HPC_GPU/curl_observability_reference.html) | Prometheus, Alertmanager, Grafana, Loki, OpenTelemetry, Tempo, Jaeger, Elasticsearch, slurmrestd and Redfish APIs |
| [Observability with curl: Cheat Sheet](https://kchester12.github.io/HPC_GPU/curl_observability_cheatsheet.html) | The core commands worth knowing by heart, plus helper scripts in [`scripts/`](scripts/) |
| [From sbatch to REST: API-Driven Slurm Jobs](https://kchester12.github.io/HPC_GPU/slurm_sbatch_to_rest.html) | Submitting and monitoring Slurm jobs through slurmrestd, and staging test case data without a login shell |
| [GPU & CUDA HPC Sysadmin Workflow](https://kchester12.github.io/HPC_GPU/gpu_cuda_hpc_runbook.html) | Bottom-up troubleshooting for Linux GPU nodes, from PCIe and driver up to scheduler isolation and hardware faults |
| [Slurm GPU Partition Hardening Checklist](https://kchester12.github.io/HPC_GPU/slurm_gpu_hardening.html) | Security checklist for GPU nodes on Rocky Linux 9: isolation, access control, drivers, containers, monitoring, firmware |
| [NCCL and GPUDirect RDMA](https://kchester12.github.io/HPC_GPU/nccl_gpudirect_rdma.html) | NCCL collectives, GPUDirect RDMA mechanics, and why PCIe topology decides multi-node GPU performance |
| [InfiniBand and RoCE for HPC Schedulers](https://kchester12.github.io/HPC_GPU/infiniband_roce_hpc.html) | IB vs. RoCE v2, failure modes, diagnostic tools, and fabric-aware placement in LSF and Slurm |
| [NVMe/TCP vs NFS over RDMA](https://kchester12.github.io/HPC_GPU/nvme_tcp_vs_nfs_rdma.html) | Block transport vs. shared filesystem in HPC and EDA storage designs, with troubleshooting commands |
| [Fairshare and Scheduler Tuning](https://kchester12.github.io/HPC_GPU/job_scheduling_tuning.html) | How LSF, Slurm, and Grid Engine compute fairshare priority and what to tune when delays creep up |
| [After an OOM Kill: Reboot or Not?](https://kchester12.github.io/HPC_GPU/oom_recovery.html) | Checking whether a node recovered cleanly from an OOM event, and preventing it on cluster nodes |
| [Ansible Primer for HPC Compute Nodes](https://kchester12.github.io/HPC_GPU/ansible_primer.html) | A first playbook for node_exporter and slurm.conf, and how to run it safely on a live cluster |
| [How I Run an HPC Cluster](https://kchester12.github.io/HPC_GPU/how-i-run-an-hpc-cluster.html) | End-to-end walkthrough of running an HPC cluster, from job submission through lifecycle and onboarding, built from day-to-day operations work |


## Discussions

Design questions and tradeoffs live at **https://kchester12.github.io/HPC_GPU/discussions.html**. The list builds itself from the files in the `_discussions` folder, newest first.

### Adding a discussion

1. Copy `DISCUSSION_TEMPLATE.md` into the `_discussions` folder.
2. Rename it after the topic, lowercase with dashes, for example `mig-vs-mps-sharing.md`.
3. Edit the title, date, tags, and summary at the top, write the discussion in Markdown, and commit.

It appears on the Discussions page within a minute or two. There's no index to update.

## Notes

- Runbook pages are standalone HTML files with no external libraries or network calls.
- Examples use generic hostnames and illustrative output. Defaults and parameter names vary by version, so check vendor and scheduler documentation before changing production settings.

Author: Koushik Chaudhuri · [LinkedIn](https://www.linkedin.com/in/koushik-chaudhuri-06211a4)
