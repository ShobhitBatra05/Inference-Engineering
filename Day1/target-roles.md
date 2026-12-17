# Target Roles in Inference Engineering (CKA + DevOps Background)

After going through the 4 layers of inference engineering in [introduction.md](./introduction.md), one thing became pretty clear to me: you don't need to be writing custom CUDA kernels to get into this space.

Coming from a DevOps and Kubernetes (CKA) background, a lot of the skills I already have (or am building) map well to the infrastructure, runtime, and production side of LLM serving. Here are the main roles I'm keeping on my radar.

## 1. AI / GPU Infrastructure Engineer
This feels like the closest natural step from CKA and Kubernetes work. The focus is on running and maintaining GPU clusters rather than touching model internals.

What this role typically involves:
- Managing GPU Kubernetes clusters (GKE, EKS, AKS, or bare-metal setups)
- Working with the NVIDIA GPU Operator
- GPU sharing and partitioning (MIG, time-slicing)
- High-speed networking between nodes and GPUs (NVLink, RDMA)
- Node autoscaling and keeping an eye on GPU health monitoring

## 2. MLOps / LLMOps Engineer (Inference-Focused)
More focused on the lifecycle of getting models into production and keeping them fast and affordable to run.

Typical responsibilities:
- Deploying, versioning, benchmarking, and scaling LLMs in production
- Setting up CI/CD pipelines for models
- Managing serving runtimes like vLLM, SGLang, KServe, and Triton
- Bringing down cost per million tokens

## 3. AI / ML Platform Engineer
Instead of deploying a single model for one team, this role is about building the shared internal serving platform that product teams rely on to use LLMs.

Things you end up building and owning:
- Internal AI gateways and token-based rate limiting
- Multi-LoRA serving setups
- Prefix-cache-aware routing
- Fast cold starts when scaling models up
- FinOps and usage chargeback across internal teams

## 4. Inference Engineer (Systems / Deployment Track)
This sits right at the boundary of Layer 2 (Runtime) and Layer 3 (Production). It's less about cluster plumbing and more about squeezing the best performance out of the serving stack for a given budget.

Core focus:
- Picking the right serving engine, quantization format, and parallelism strategy
- Hitting latency SLOs like TTFT (Time To First Token) and TPOT/ITL (Time Per Output Token / Inter-Token Latency)
- Keeping GPU costs as low as possible while meeting those targets

## 5. AI Infrastructure SRE
Classic SRE mindset applied to GPU fleets and inference pipelines, where hardware issues show up much more often than with standard CPU workloads.

Day-to-day focus:
- Reliability and enforcing SLOs on inference latency and throughput
- Handling GPU hardware failures (XID errors, ECC memory faults, NVLink faults)
- Capacity planning for GPU clusters
- Multi-region failover and high availability

---

## My Takeaway

My strength sits around Kubernetes, infrastructure, and operations, so I don't need to feel blocked by Layer 4 (Kernels) right now. Focusing on Layer 2 (serving engines like vLLM and SGLang) and Layer 3 (deploying, partitioning, and operating models on GPU clusters) gives me a direct path into roles like **AI/GPU Infra Engineer**, **LLMOps**, or a **Systems-focused Inference Engineer**.
