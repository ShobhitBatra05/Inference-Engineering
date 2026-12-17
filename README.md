# Inference Engineering

My day-by-day learning journey from **DevOps / CKA** into **LLM Inference Engineering & AI Infrastructure**.

- **Roadmap & Checklist:** [ROADMAP.md](./ROADMAP.md)

## Daily Learning Log

| Day | Topic | Notes |
| :--- | :--- | :--- |
| Day 1 | Introduction to Inference Engineering (The 4 Layers) & Target Roles | [Day1/introduction.md](./Day1/introduction.md), [Day1/target-roles.md](./Day1/target-roles.md) |

## Featured Labs

*Milestone projects from [ROADMAP.md](./ROADMAP.md#3-phased-learning-checklist):*

- [labs/01-vllm-k8s-observability/](./labs/01-vllm-k8s-observability/) — vLLM on K8s + weight caching + DCGM/vLLM Grafana dashboard
- [labs/02-vllm-benchmarking-tuning/](./labs/02-vllm-benchmarking-tuning/) — Concurrency load tests + default vs. tuned Pareto charts
- [labs/03-gpu-sizer-and-quantization/](./labs/03-gpu-sizer-and-quantization/) — `gpu_sizer.py` CLI + BF16 vs. FP8/INT4 benchmark
- [labs/04-k8s-inference-platform/](./labs/04-k8s-inference-platform/) — vLLM + KEDA + inference-aware gateway + canary rollout + cost analysis
- [labs/05-ai-sre-reliability-runbooks/](./labs/05-ai-sre-reliability-runbooks/) — Alert rules, SLO dashboard, chaos drill & GPU incident runbook

## Questions I'll Be Able to Answer After Completing This Roadmap

- How do I size GPUs, pick quantization (BF16 / FP8 / INT4), and choose the right parallelism strategy for a given model, context length, and concurrency target?
- How do I diagnose and fix **TTFT** vs. **TPOT** latency spikes in production?
- How do I schedule GPU workloads on Kubernetes, reduce model cold-start times, and autoscale using custom inference metrics?
- How do I reduce `$/1M tokens` using inference-aware routing, quantization, multi-LoRA serving, and better GPU SKU selection?
- How do I detect and recover from GPU hardware failures (**XID**, **ECC**, **NVLink**) without dropping live streaming traffic?


