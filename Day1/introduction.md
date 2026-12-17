# Day 1: Introduction to Inference Engineering

> **Resource:** YouTube video by **Vizuara** — *What Exactly is Inference Engineering?*

---

## Why Inference Engineering Matters

When most people interact with an LLM, they only see the final output — the stream of tokens appearing on screen — or pay attention to surface-level metrics like **TTFT (Time To First Token)**.

Similarly, many engineers jumping into the field start directly at the deployment stage: learning about GPUs and figuring out how to host a model on one.

In reality, **Inference Engineering is much broader than just deploying models on GPUs.** It is a full-stack discipline spanning **4 core layers**, from model architecture all the way down to low-level GPU programming.

---

## The 4 Layers of Inference Engineering

```text
+------------------------------------------------------------------+
|  1. Foundation Layer  — Model Optimizations (MoE, Quant, etc.)   |
+------------------------------------------------------------------+
|  2. Runtime Layer     — Inference Engines (vLLM, SGLang)         |
+------------------------------------------------------------------+
|  3. Production Layer  — GPU Deployment, Scaling & Partitioning   |
+------------------------------------------------------------------+
|  4. Kernels Layer     — Low-Level GPU Programming                |
+------------------------------------------------------------------+
```

### 1. Foundation Layer
Focuses on architectural and algorithmic optimizations built into LLMs that directly impact **inference speed, memory usage, and cost**.

Key concepts include:
- **Attention Variants** (optimizing how attention is computed and cached)
- **Mixture of Experts (MoE)** (activating only a subset of parameters per token)
- **State Space Models (SSMs)** (alternative architectures to standard Transformers)
- **Quantization** (reducing precision to shrink model size and speed up inference)
- **Speculative Decoding / Speculative Prediction** (using smaller draft models or guesses to accelerate token generation)
- **Multi-Token Prediction** (predicting multiple tokens at once instead of one at a time)

---

### 2. Runtime Layer
The core **inference serving engines** responsible for efficiently executing models and serving requests.

Popular engines include:
- **vLLM**
- **SGLang**

---

### 3. Production Layer
This is where models are actually deployed on GPUs using inference engines and managed in real-world environments.

Key responsibilities include:
- Deploying and serving models on GPU infrastructure
- **Partitioning heavy models** across multiple GPUs so large models can fit in memory and run efficiently
- Managing serving reliability, throughput, and latency metrics (such as **TTFT**)

---

### 4. Kernels Layer
The lowest layer of the stack, focused on **GPU-level programming**.

- Writing and optimizing low-level GPU kernels so computations utilize hardware as efficiently as possible.

---

## How a User Request Actually Flows

While the 4 layers above follow the conceptual/learning order, in a live system a user request flows through them like this:

```text
           Users / Applications (Prompt -> Tokens, TTFT)
                                 │
                                 ▼
+------------------------------------------------------------------+
|  Production Layer                                                |
|  Routing, Scaling & Multi-GPU Model Partitioning                 |
+------------------------------------------------------------------+
                                 │
                                 ▼
+------------------------------------------------------------------+
|  Runtime Layer (vLLM, SGLang)                                    |
|  Schedules requests & executes the Foundation Model              |
|  (Attention variants, MoE, Quantization, Speculative Decoding)   |
+------------------------------------------------------------------+
                                 │
                                 ▼
+------------------------------------------------------------------+
|  Kernels Layer                                                   |
|  Low-level GPU kernels executing the actual computations         |
+------------------------------------------------------------------+
                                 │
                                 ▼
                            GPU Hardware
```

---

## Quick Summary

| Layer | Focus Area | Examples / Key Concepts |
| :--- | :--- | :--- |
| **1. Foundation** | Model-level inference optimizations | Attention variants, MoE, State Space Models, Quantization, Speculative Prediction, Multi-Token Prediction |
| **2. Runtime** | Inference serving engines | vLLM, SGLang |
| **3. Production** | Deploying & managing models on GPUs | GPU deployment, partitioning heavy models across GPUs, serving at scale |
| **4. Kernels** | Hardware-level optimization | Low-level GPU programming |

---

## Key Takeaway

Inference Engineering isn't just about spinning up a GPU and serving an LLM — it connects **model design**, **serving runtimes**, **production deployment**, and **low-level GPU kernels** to deliver fast, cost-effective token generation.
