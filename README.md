<div align="center">

# Gustavo Pessarelo

### AI Inference Engineering · GPU Computing · Scientific & Embedded Systems

**Data Scientist @ Itaú Unibanco · MSc Mechanical Engineering @ UFABC**

Building high-performance systems across **LLM inference, GPU computing, scientific simulation and constrained hardware**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gustavo_Pessarelo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gustavopessarelo/)
[![Email](https://img.shields.io/badge/Email-gustavo.pessarelo%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gustavo.pessarelo@gmail.com)

</div>

---

## About

I work on **AI and machine learning systems in large-scale financial and regulated environments**, with experience in anomaly detection, distributed data processing, generative AI and multi-agent architectures.

My engineering and research interests: **AI inference, high-performance computing and scientific computing**. I focus on measuring and optimizing the behavior of systems under latency, memory and computational constraints.

---

## Featured Engineering

### [Local Inference Engineering Platform](https://github.com/GustavoPessarelo/local-multi-agent-llm)

**Local experimentation platform for multi-agent LLM architectures, inference runtimes and computational resource optimization.**

<div align="center">
  <img
    src="https://raw.githubusercontent.com/GustavoPessarelo/local-multi-agent-llm/main/docs/figures/inference_architecture.svg"
    width="750"
    alt="LLM Inference Runtime Architecture"
  />
</div>

- Custom PyTorch inference runtime with persistent CPU weight residency and GPU memory management.
- Memory-aware model placement, eviction and graph-aware prefetching.
- Asynchronous CUDA transfers, pinned memory, packed weight transfers and double buffering.
- BF16, INT8, INT4, NF4 and mixed-precision execution.
- Persistent prefix KV caching with CPU/GPU residency.
- Unified OpenAI-compatible gateway integrating PyTorch, vLLM and TensorRT-LLM.
- Recursive multi-agent orchestration, persistent memory, structured tool execution and execution tracing.

#### Custom Inference Runtime Optimizations

| Optimization | Baseline | Optimized | Improvement |
| :--- | ---: | ---: | ---: |
| Model weight memory (Qwen 7B) | 14.19 GiB | 4.51 GiB | **68.2% reduction** |
| Decode latency (Qwen 7B) | 783.6 ms/token | 34.6 ms/token | **22.6× speedup** |
| Mixed-model replay | 20.52 s | 9.05 s | **2.27× speedup** |
| Exposed CUDA transfer wait | 13.47 s | 11.42 s | **15.3% reduction** |
| Model residency (LRU) | 26.08 s | 23.05 s | **11.6% reduction** |
| TTFT — 32K context (KV reuse) | 6,223 ms | 2,591 ms | **58.4% reduction** |

All results were obtained on a single NVIDIA RTX 5070 (12 GB),
AMD Ryzen 9 7950X and 64 GB DDR5 RAM.

<div align="center">
<img
  src="https://raw.githubusercontent.com/GustavoPessarelo/local-multi-agent-llm/main/docs/figures/02_quantization_decode.svg"
  width="750"
/>
</div>
#### Inference benchmarks

Qwen2.5-3B-Instruct · BF16 · Single NVIDIA RTX 5070 (12 GB)

| Inference backend | Single request (tok/s) | 3 concurrent requests (aggregate tok/s) |
| :--- | ---: | ---: |
| Custom PyTorch baseline | 20.24 | 22.45 |
| vLLM | 32.39 | 76.45 |
| NVIDIA TensorRT-LLM | 84.12 | 230.55 |

**10.27× higher aggregate concurrent throughput** with TensorRT-LLM relative to the custom PyTorch baseline under the tested workload.

**Current work:** systematic evaluation of output quality, task success and tool-calling reliability. Planned extensions include resource-aware scheduling and heterogeneous multi-GPU and multi-node inference, with experiments in tensor and pipeline parallelism.

`Python` · `PyTorch` · `vLLM` · `TensorRT-LLM` · `LLM Inference` · `Quantization` · `Multi-Agent Systems` · `Performance Benchmarking`

---

### [ATLAS](https://github.com/GustavoPessarelo/ATLAS)

**ESP8266 graphics engine and experimental microconsole.**

Generates color composite video directly from GPIO while sharing a 160 MHz CPU with software rendering.

<img
  src="https://raw.githubusercontent.com/GustavoPessarelo/ATLAS/main/assets/demo_atlas.gif"
  width="650"
/>

`C++` · `Xtensa Assembly` · `Embedded Systems` · `Computer Graphics` · `Performance Optimization`

Key work includes cycle-sensitive video timing, packed framebuffers, software rasterization, clipping, lighting and depth buffering.

---

### [CUDA Particle Simulation](https://github.com/GustavoPessarelo/gpu_cuda-particle-simulation)

GPU-oriented simulation project focused on **parallel algorithms and performance engineering**.

<img
  src="https://raw.githubusercontent.com/GustavoPessarelo/gpu_cuda-particle-simulation/gpu_colision/docs/particle_demo.gif"
  width="550"
/>

`CUDA C++` · `GPU Computing` · `Parallel Algorithms` · `Memory Optimization` · `Benchmarking`

Explores CPU vs GPU execution, CUDA kernel design, memory-access patterns, spatial acceleration and scalable collision processing.

---

## Research

### GPU-Accelerated Electrical Percolation

Monte Carlo and graph-based simulation of conductive networks in polymer composites containing graphene and carbon nanotubes.

`CUDA` · `C++` · `Monte Carlo` · `Graph Algorithms` · `Scientific Computing`

**Honorable Mention — UFABC Scientific Initiation Congress**

### Machine Learning for Aerospace Propulsion

MSc research applying machine learning to **combustion and chemically reactive systems**, including hypergolic propulsion and ignition-delay modeling.

`Machine Learning` · `Combustion` · `Propulsion` · `Optimization` · `Scientific ML`

---

## Core Stack

**AI Inference & LLM Systems**
PyTorch · vLLM · NVIDIA TensorRT-LLM · Model Quantization · LLM Serving · Multi-Agent Systems · RAG · Inference Benchmarking

**AI & Data**
Python · scikit-learn · XGBoost · SQL · PySpark · AWS · Machine Learning · Distributed Data Processing

**Performance & Systems**
C++ · CUDA C++ · Parallel Computing · Assembly · Embedded Systems · Profiling · Memory Optimization

**Engineering**
Numerical Methods · Monte Carlo · CFD · Propulsion · Combustion · GNC · Telemetry · Complex Systems

---

## What I like working on

Problems constrained by:

**latency · memory · compute · scale · physical behavior · reliability**

---

<div align="center">

**AI Inference Engineering · HPC · GPU Computing · ML Engineering · Scientific Computing · Aerospace Software**

</div>
