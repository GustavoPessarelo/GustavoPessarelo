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

### Local Multi-Agent LLM Framework & Inference Engineering Platform

**Local experimentation platform for multi-agent LLM architectures, inference runtimes and computational resource optimization.**

```mermaid
flowchart TD
    REQ[Inference Request] --> GW[OpenAI-Compatible Gateway]

    GW --> PT
    GW --> VL[vLLM]
    GW --> TRT[TensorRT-LLM<br/>PyTorch Executor]

    subgraph CUSTOM["Custom PyTorch Inference Runtime"]
        PT[Request Processing]

        PT --> REG

        subgraph HOST["Host Memory"]
            REG[Persistent Model Registry]
            REG --> Q[BF16 / INT8 / INT4 / NF4 / Mixed]
        end

        Q --> MEM[Memory Admission and Placement]

        MEM --> SCH[Resource Scheduler]

        SCH --> POL["On-demand / LRU / LFU<br/>Cost-aware / Graph-aware"]

        POL --> TRANS
        POL --> KV

        subgraph CUDA["CUDA Transfer Engine"]
            TRANS[Pinned Host Memory]
            TRANS --> ASYNC[Asynchronous CUDA Streams]
            ASYNC --> PACK[Packed Weight Transfers]
            PACK --> DB[Double Buffering]
        end

        subgraph CACHE["Persistent KV Cache"]
            KV[Prefix Matching]
            KV --> RES[CPU / GPU Cache Residency]
            RES --> REST[Cache Restoration and Eviction]
        end

        DB --> EXEC[Transformer Execution]
        REST --> EXEC

        EXEC --> DEC[Prefill and Decode]
    end

    VL --> NATIVE[Independent Native Runtime Management]
    TRT --> NATIVE

    DEC --> GPU
    NATIVE --> GPU

    GPU["NVIDIA RTX 5070 — 12 GB GDDR7"]

    classDef runtime fill:#17365D,stroke:#3974c5,color:#fff
    classDef memory fill:#40335E,stroke:#8268b5,color:#fff
    classDef cuda fill:#62451C,stroke:#be8439,color:#fff
    classDef hardware fill:#294600,stroke:#76b900,color:#fff

    class PT,REG,Q,EXEC,DEC runtime
    class MEM,SCH,POL,KV,RES,REST memory
    class TRANS,ASYNC,PACK,DB cuda
    class GPU hardware
```

<img
  src="https://raw.githubusercontent.com/GustavoPessarelo/local-multi-agent-llm/main/docs/figures/02_quantization_decode.svg"
  width="750"
/>

- Integration with PyTorch, vLLM and NVIDIA TensorRT-LLM.
- Configurable agents and models, hierarchical task delegation, conditional routing, persistent memory and stateful workflows.
- Dynamic CPU/GPU model residency, on-demand model loading and multiple numerical precisions and quantization strategies.
- Tool execution, independent reviewers, context management and detailed execution tracing.
- Benchmarking infrastructure for latency, throughput, concurrency and memory utilization.

#### Inference benchmarks

Qwen2.5-3B-Instruct · BF16 · Single NVIDIA RTX 5070 (12 GB)

| Inference backend | Single request (tok/s) | 3 concurrent requests (aggregate tok/s) |
| :--- | ---: | ---: |
| Custom PyTorch baseline | 20.24 | 22.45 |
| vLLM | 32.39 | 76.45 |
| NVIDIA TensorRT-LLM | 84.12 | 230.55 |

**10.27× higher aggregate concurrent throughput** with TensorRT-LLM relative to the custom PyTorch baseline under the tested workload.

Results are specific to the tested hardware, model, precision and workload; they are not universal comparisons between inference engines.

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
