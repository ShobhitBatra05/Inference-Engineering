# Inference Engineering Roadmap (CKA → AI Infrastructure, MLOps & Production Inference)

A Kubernetes-first, hands-on roadmap from **DevOps / CKA** into **LLM Inference Engineering & AI Infrastructure** (skipping CUDA kernel writing for now).

---

## 1. The 4-Layer Stack & Learning Order (Outside-In)

| Layer | Scope | Target Depth |
| :--- | :--- | :--- |
| **1. Foundation** | Attention variants (GQA/MLA), MoE, quantization, speculative decoding, KV cache | Operational fluency |
| **2. Runtime** | vLLM, SGLang, TensorRT-LLM, Triton | Deep hands-on |
| **3. Production** | Kubernetes, GPU Operator, LWS, AI Gateways, KEDA, DCGM, SRE | Primary strength (CKA) |
| **4. Kernels** | CUDA, Triton, FlashAttention, FlashInfer | Hardware/symptom awareness only |

```mermaid
flowchart LR
    P0["Phase 0: GPU Basics & Metrics"]
    P1["Phase 1: Layer 3 Basics + Layer 2"]
    P2["Phase 2: Layer 2 Deep Dive"]
    P3["Phase 3: Operational Layer 1 & GPU Sizing"]
    P4["Phase 4: Advanced Layer 3 & Platform"]
    P5["Phase 5: AI Infra SRE"]
    P0 --> P1 --> P2 --> P3 --> P4 --> P5
```

---

## 2. Target Roles (All 5 Covered)

| Role | Primary Phases | Core Focus |
| :--- | :--- | :--- |
| **1. AI / GPU Infrastructure Engineer** | 0, 1, 3, 4, 5 | GPU K8s clusters, GPU Operator, MIG/DRA, NVLink/RDMA, Karpenter, LWS |
| **2. MLOps / LLMOps Engineer (Inference)** | 1, 2, 3, 4 | vLLM/SGLang/KServe, model lifecycle & CI/CD, weight caching, quantization, eval gates |
| **3. AI / ML Platform Engineer** | 1, 2, 4 | Gateway API Inference Extension / llm-d / Envoy AI Gateway, routing, multi-LoRA, rate limiting, FinOps |
| **4. Inference Engineer (Systems / Deployment)** | 2, 3, 4 | Engine tuning, batching/caching, VRAM sizing, TP/PP/DP, PD disaggregation, Pareto goodput |
| **5. AI Infrastructure SRE** | 1, 4, 5 | TTFT/TPOT SLOs, DCGM alerts, XID/ECC/NVLink remediation, graceful drain, failover, chaos drills |

---

## 3. Phased Learning Checklist

### Phase 0: GPU Fundamentals, Metrics & Setup (Week 1)
- [ ] What a GPU is (CPU vs. GPU, SMs, Tensor Cores, GDDR vs. HBM)
- [ ] GPU types & NVIDIA lineup: smallest/cheapest to flagship (`T4`, `L4`, `A10G`, `RTX 4090/5090`, `L40S`, `A100`, `H100`, `H200`, `B200 / GB200`)
- [ ] GPU form factors & ecosystem: PCIe vs. SXM, cloud GPU instance families (GCP/AWS), AMD Instinct & Google TPU awareness
- [ ] Key GPU specs: VRAM capacity, memory bandwidth, TFLOPS (BF16/FP8/FP4), interconnects
- [ ] Core inference metrics: TTFT, TPOT/ITL, Throughput, Goodput, Prefill vs. Decode
- [ ] Set up low-cost starter GPU access (e.g., L4 / A10G / RTX 4090)

### Phase 1: Layer 3 Basics + Layer 2 Hands-On — LLMs on K8s (Weeks 2–3)
- [ ] Deploy **vLLM** and **SGLang** serving a 7B–8B open-weight model (OpenAI-compatible API)
- [ ] Deploy vLLM on Kubernetes (`Deployment` + `Service`, `nvidia.com/gpu`, PVC/object-storage weight caching)
- [ ] **NVIDIA GPU Operator** (drivers, container toolkit, device plugin, NFD, DCGM exporter)
- [ ] GPU node scheduling: taints, tolerations, nodeSelector, nodeAffinity
- [ ] GPU sharing & scheduling: Dedicated vs. Time-Slicing vs. MPS vs. MIG, and Kubernetes **DRA**
- [ ] Observability: **Prometheus + Grafana** scraping **DCGM Exporter** + vLLM `/metrics` (TTFT, TPOT, KV-cache %, waiting queue, SM/HBM util)
- [ ] **Milestone Lab 1 (`labs/01-vllm-k8s-observability/`):** vLLM on K8s + weight caching + DCGM/vLLM Grafana dashboard

### Phase 2: Layer 2 Deep Dive — Runtime Internals & Benchmarking (Weeks 4–5)
- [ ] Engine internals: Continuous Batching, PagedAttention, Chunked Prefill, Prefix Caching (APC / RadixAttention)
- [ ] Runtime tuning knobs (`--gpu-memory-utilization`, `--max-model-len`, `--max-num-seqs`, `--max-num-batched-tokens`, `--enable-prefix-caching`, `--enable-chunked-prefill`, `--tensor-parallel-size`)
- [ ] Load testing & Pareto benchmarking (`vllm bench serve`, `genai-perf`, GuideLLM) across concurrency & prompt shapes
- [ ] Engine comparison: vLLM vs. SGLang (plus TensorRT-LLM / NVIDIA NIM / Triton awareness)
- [ ] **Milestone Lab 2 (`labs/02-vllm-benchmarking-tuning/`):** Concurrency load tests + default vs. tuned Pareto charts

### Phase 3: Operational Layer 1, GPU Sizing & Layer 4 Awareness (Weeks 6–7)
- [ ] VRAM & KV-cache sizing math (weights + KV cache per token × context × concurrency + overhead)
- [ ] Roofline intuition: Prefill (compute-bound / FLOPS) vs. Decode (memory-bandwidth-bound)
- [ ] Architecture impacts on serving: MHA vs. GQA vs. MLA, Dense vs. MoE, Speculative Decoding
- [ ] Quantization in practice: BF16 vs. FP8 vs. INT4 (AWQ/GPTQ) and GPU architecture support
- [ ] **GPU sizing & SKU selection:** picking the right GPU size/count for a model + concurrency + SLA (single bigger GPU vs. multi-GPU TP, optimizing `$/1M tokens`)
- [ ] Layer 4 hardware awareness (no CUDA coding): PCIe vs. NVLink vs. InfiniBand/RDMA, FlashAttention/FlashInfer/CUDA Graphs concepts, `nvidia-smi` / `nvidia-smi topo -m`
- [ ] **Milestone Lab 3 (`labs/03-gpu-sizer-and-quantization/`):** `gpu_sizer.py` CLI + BF16 vs. FP8/INT4 benchmark

### Phase 4: Advanced Layer 3 — Multi-Node, AI Gateways, Scaling & MLOps (Weeks 8–10)
- [ ] Parallelism strategies: Data (DP), Tensor (TP), Pipeline (PP), Expert (EP); `/dev/shm` for NCCL
- [ ] Multi-node inference on K8s with **LeaderWorkerSet (LWS)**
- [ ] Inference-aware routing: **Kubernetes Gateway API Inference Extension**, **llm-d**, **Envoy AI Gateway**, LiteLLM (prefix-cache-aware & KV-load-aware routing)
- [ ] AI Platform features: token-based rate limiting, auth, multi-LoRA serving, FinOps (`$/1M tokens`)
- [ ] Autoscaling & cold starts: **KEDA** / custom-metric HPA (queue depth & KV-cache %), Karpenter / spot GPUs, model weight streaming & fast startup
- [ ] **Disaggregated Prefill / Decode (PD)** architecture (vLLM / SGLang / llm-d / NVIDIA Dynamo)
- [ ] MLOps lifecycle: KServe / model registries, CI/CD with automated latency/eval gates, canary rollouts
- [ ] **Milestone Lab 4 (`labs/04-k8s-inference-platform/`):** vLLM + KEDA + inference-aware gateway + canary rollout + cost analysis

### Phase 5: AI Infrastructure SRE — Reliability, GPU Health & Failover (Weeks 11–12)
- [ ] Inference SLOs, error budgets (p95/p99 TTFT, TPOT, streaming completion) & capacity planning
- [ ] Prometheus burn-rate & KV-cache saturation alerting
- [ ] GPU failure modes: **XID errors**, uncorrectable **ECC errors**, **NVLink/RDMA degradation**, thermal throttling
- [ ] Automated GPU health checks (DCGM / Node Problem Detector) & auto-cordon/drain
- [ ] Graceful pod draining for streaming LLM traffic (`preStop`, readiness probes), overload shedding & circuit breakers
- [ ] Multi-zone / multi-region failover & GPU pod chaos drill
- [ ] **Milestone Lab 5 (`labs/05-ai-sre-reliability-runbooks/`):** Alert rules, SLO dashboard, chaos drill & GPU incident runbook

---

## 4. Final Repo Structure

Fits your existing `inference-engineering` repo (`README.md` daily index + `Day1/`, `Day2/` folders) while separating polished multi-day labs:

```text
inference-engineering/
├── README.md                          # Daily learning index + links to ROADMAP.md & featured labs
├── ROADMAP.md                         # This checklist
│
├── Day1/                              # Daily learning notes, diagrams, takeaways
├── Day2/
├── Day3/
│
├── labs/                              # Polished, reproducible milestone projects (LinkedIn & resume)
│   ├── 01-vllm-k8s-observability/
│   ├── 02-vllm-benchmarking-tuning/
│   ├── 03-gpu-sizer-and-quantization/
│   ├── 04-k8s-inference-platform/
│   └── 05-ai-sre-reliability-runbooks/
│
├── dashboards/                        # Exported Grafana JSONs & Prometheus alert rules
└── benchmarks/                        # Load-test scripts, raw results & charts
```

---

## 5. Build-in-Public Cadence

- **Start:** Post 3–4 concrete takeaways from the **CNCF New Delhi** event (positioning: CKA → K8s + GPU inference).
- **Ongoing:** Log daily learning quietly in `DayN/`; post on LinkedIn every **1–2 weeks** only when shipping a milestone lab, benchmark graph, or debugging takeaway.

---

## 6. Interview Prep Topics (All 5 Roles)

- [ ] Sizing GPUs, quantization, and parallelism for a target model, context length, and concurrency
- [ ] Debugging TTFT vs. TPOT latency spikes
- [ ] GPU scheduling on K8s, fast cold starts, and custom-metric autoscaling
- [ ] Cutting `$/1M tokens` via routing, quantization, multi-LoRA, and SKU selection
- [ ] Detecting & recovering from GPU XID/ECC/NVLink failures without dropping streaming traffic
