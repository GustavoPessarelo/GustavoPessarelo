<div align="center">

# Gustavo Pessarelo

### Applied AI · Scientific Computing · GPU & Parallel Computing · Embedded Systems

**Building intelligent and high-performance systems — from agentic AI and machine learning to GPU simulation and graphics on constrained hardware.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gustavo_Pessarelo-0A66C2?style=flat-square\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/gustavopessarelo/)
[![GitHub](https://img.shields.io/badge/GitHub-GustavoPessarelo-181717?style=flat-square\&logo=github\&logoColor=white)](https://github.com/GustavoPessarelo)
[![Email](https://img.shields.io/badge/Email-gustavo.pessarelo%40gmail.com-EA4335?style=flat-square\&logo=gmail\&logoColor=white)](mailto:gustavo.pessarelo@gmail.com)

</div>

---

## About me

I am a **Data Scientist and Aerospace Engineer** working at the intersection of artificial intelligence, scientific computing and high-performance systems.

Professionally, I develop **AI and machine learning systems for large-scale financial and regulated environments**, working with anomaly detection, behavioral modeling, distributed data processing, GenAI and multi-agent architectures.

In parallel, my engineering and research work explores problems where **software performance, physics and computational constraints matter**: GPU-accelerated simulation, aerospace propulsion, embedded systems, numerical modeling and low-level graphics.

I am particularly interested in systems where better algorithms are not enough — **architecture, memory, latency and hardware utilization also determine what is possible.**

---

## What I build

| Area                     | Current focus                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| **Applied AI**           | Agentic AI, multi-agent systems, LLMs, RAG, NLP and intelligent automation                  |
| **Machine Learning**     | Anomaly detection, behavioral modeling, predictive modeling and scientific ML               |
| **GPU Computing**        | CUDA, Monte Carlo simulation, parallel algorithms and performance optimization              |
| **Scientific Computing** | Numerical simulation, complex systems, physical modeling and optimization                   |
| **Embedded Systems**     | Low-level graphics, microcontrollers, real-time constraints and hardware/software co-design |
| **Aerospace**            | Propulsion, combustion, CFD, GNC, telemetry and multidisciplinary systems                   |

---

# Featured Engineering

## ATLAS

> **Graphics on a microcontroller, from geometry to the video signal.**

[ATLAS](https://github.com/GustavoPessarelo/ATLAS) is an experimental graphics engine and microconsole built around the **ESP8266**.

The current system generates color composite video directly from GPIO while sharing the same 160 MHz CPU with rendering workloads.

Some of the engineering challenges include:

* color composite video generation
* cycle-sensitive video timing
* Xtensa assembly scanline generation
* packed 4-bit framebuffer
* cooperative rendering during video blanking
* software rasterization
* clipping and culling
* flat lighting
* optional 8-bit depth buffering
* extremely constrained RAM and CPU budgets

```text
        Game / Scene
             │
             ▼
      Software Renderer
             │
             ▼
      Packed Framebuffer
             │
             ▼
   Scan Program Compilation
             │
             ▼
    Xtensa Assembly Scanout
             │
             ▼
        GPIO Resistor DAC
             │
             ▼
      Composite Video
```

**Stack:** C++ · Xtensa Assembly · ESP8266 · PlatformIO · Computer Graphics · Embedded Systems

→ **[Explore ATLAS](https://github.com/GustavoPessarelo/ATLAS)**

---

## CUDA Particle Simulation

A GPU-oriented particle simulation project designed to explore **parallel computation, collision processing and GPU performance engineering**.

Rather than treating CUDA only as an acceleration layer, the project explores how algorithms need to be redesigned around GPU execution characteristics.

Topics include:

* CPU vs GPU execution
* CUDA kernels
* thread and block organization
* memory-access patterns
* parallel collision processing
* spatial acceleration
* benchmarking
* scalability analysis

**Stack:** CUDA C++ · C++ · GPU Computing · Parallel Algorithms · Performance Engineering

→ **[View repository](https://github.com/GustavoPessarelo/gpu_cuda-particle-simulation)**

---

# Research

### GPU-Accelerated Electrical Percolation Simulation

Computational modeling of electrical percolation in polymer composites containing graphene and carbon nanotubes.

The work combines:

`Monte Carlo simulation` · `Graph algorithms` · `Spatial partitioning` · `Numerical methods` · `CUDA` · `Parallel computing`

The simulation models conductive-network formation considering filler concentration, geometry, spatial distribution, contact resistance and quantum tunneling effects.

The project received an **Honorable Mention at the UFABC Scientific Initiation Congress**.

---

### Machine Learning for Aerospace Propulsion

My MSc research in Mechanical Engineering investigates the use of **machine learning for complex chemically reactive systems**, with emphasis on combustion and hypergolic propulsion.

Research interests include:

* ignition delay prediction
* green hypergolic propellants
* combustion modeling
* surrogate modeling
* gradient boosting
* neural networks
* simulation-driven ML
* multidisciplinary optimization

---

## Technical stack

<details>
<summary><b>AI & Machine Learning</b></summary>
<br>

Python · PyTorch · scikit-learn · XGBoost · Statistical Modeling · Anomaly Detection · Unsupervised Learning · NLP · Computer Vision · LLMs · RAG · Multi-Agent Systems

</details>

<details>
<summary><b>Data & Production Systems</b></summary>
<br>

SQL · PySpark · AWS · S3 · Glue · Athena · Redshift · APIs · Data Pipelines · MLOps · CI/CD · Distributed Processing

</details>

<details>
<summary><b>Performance & Systems</b></summary>
<br>

C++ · CUDA C++ · GPU Computing · Parallel Algorithms · Memory Optimization · Profiling · Low-Level Programming · Assembly · Embedded Systems

</details>

<details>
<summary><b>Engineering & Simulation</b></summary>
<br>

Numerical Methods · Monte Carlo · CFD · ANSYS Fluent · Aerospace Propulsion · Combustion · GNC · Telemetry · Optimization · Complex Systems

</details>

---

## Current engineering directions

```text
Applied AI
├── Agentic architectures
├── Anomaly & risk modeling
├── Large-scale unstructured data
└── Production AI systems

Scientific Computing
├── Physical-system modeling
├── Monte Carlo methods
├── Machine learning for simulation
└── Aerospace propulsion

High-Performance Computing
├── CUDA
├── Parallel algorithms
├── Memory optimization
└── GPU benchmarking

Low-Level Systems
├── Embedded C++
├── Assembly
├── Graphics pipelines
└── Hardware-constrained optimization
```

---

## Engineering principles

I tend to be most interested in problems with at least one hard constraint:

**latency · memory · compute · scale · physical behavior · reliability**

My approach usually combines:

**model the system → measure it → find the bottleneck → redesign → benchmark → iterate**

---

## Currently exploring

* High-performance GPU simulation
* Efficient inference and AI systems
* Agentic architectures for complex analytical workflows
* Software rendering on constrained hardware
* Embedded and low-latency systems
* Machine learning for combustion and propulsion
* Aerospace telemetry and guidance systems

---

<div align="center">

### Interested in

**Applied AI · ML Engineering · Scientific Computing · GPU Computing · Aerospace Software · Performance Engineering**

<br>

*"Understand the system. Measure the bottleneck. Then optimize what actually matters."*

</div>
