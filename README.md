# Hi, I'm Farrukh 👋

**AI / Applied AI Engineer** — LLM, RAG & agentic systems · Embedded & automotive software

I build LLM applications that actually hold up outside a notebook — retrieval that returns the right chunk, agents that fail safely, and evals that catch regressions before merge. My day job is production **ADAS/AD and connectivity software** in automotive, so I think about latency budgets, determinism and failure modes by default.

Currently pursuing an **M.S. in Electrical & Electronics Engineering (AI, Robotics & Control)** at METU, Ankara.

---

## 🔭 What I work on

**Applied AI / LLM systems** — *what I ship today*
Retrieval-Augmented Generation (RAG), GraphRAG, multi-agent orchestration, hybrid search + reranking, tool calling, structured output & guardrails, LLM evaluation and observability.

**Edge & on-device AI** — *where my embedded background compounds*
Model compression (quantisation, pruning, distillation), on-device inference on constrained hardware, NPU/DSP-aware optimisation, and the Python→C++ deployment path.

**Automotive & control** — *the foundation*
AUTOSAR Classic, model-based development, ISO 26262 / ASPICE workflows, telematics, CAN/UDS, ROS 2, MPC and path planning.

---

## 🚀 Featured projects

| Project | What it does | Stack |
|---|---|---|
| **[SentinelIQ](https://github.com/FarrukhAijaz/SentinelIQ)** | Multi-agent competitive-intelligence platform: autonomous collection, cross-source validation, report generation. Production-style RAG with semantic chunking, hybrid retrieval, cross-encoder reranking and confidence-based validation. | Python · n8n · Qdrant · PostgreSQL · Ollama · Docker |
| **[GraphMind](TODO-repo-link)** | GraphRAG system fusing a Neo4j knowledge graph with vector search to answer **multi-hop** questions that flat vector RAG gets wrong. LLM-based entity/relation extraction, confidence-driven graph updates. | Python · Neo4j · Qdrant · GraphRAG · Docker |
| **[EvalForge](TODO-repo-link)** | Evaluation & observability harness for LLM apps — RAGAS metrics, LLM-as-a-Judge, golden-dataset regression testing, and GitHub Actions gating so every prompt change is scored before merge. **CI for prompts.** | Python · RAGAS · Langfuse · GitHub Actions |
| **[DataOracle](TODO-repo-link)** | Self-correcting text-to-SQL analytics agent. Schema-aware RAG keeps prompts inside the context budget; execute→inspect→repair loops plus read-only sandboxing. | Python · PostgreSQL · Qdrant · n8n |
| **[AuditPilot](https://github.com/FarrukhAijaz/AuditPilot)** | Agentic compliance auditor: parent-document retrieval, contradiction retrieval, citation-grounded evidence and human-in-the-loop approval. | Python · n8n · Qdrant · RAG |
| **[ReconBridge](TODO-repo-link)** | Multi-source data reconciliation combining vector similarity, deterministic business rules and HITL conflict review for safe partial automation. | Python · PostgreSQL · Qdrant · Docker |

<!-- TODO: add a headline metric to each row once EvalForge has been run against them —
     e.g. recall@5, p95 latency, cost/query, multi-hop accuracy delta, execution accuracy.
     Numbers are the single biggest credibility upgrade available here. -->

**🚧 In progress — EdgeMind:** on-device LLM/VLM inference on embedded hardware. Quantised (INT8/INT4) inference on a single-board target, benchmarked in tokens/sec, RAM and watts against cloud inference, exposed as a service to a CAN-connected diagnostic assistant. *`llama.cpp` · ONNX Runtime · TensorRT · C++ · Jetson/RPi*

### Embedded, robotics & control

- **[MPC Lane Keeping & Obstacle Avoidance](https://github.com/FarrukhAijaz/MPC-Lane-Keeping-And-Obstacle-Avoidance)** — Model Predictive Control with modelled environmental disturbances; ~40% reduction in corrective steering effort.
- **[3D Mapping with 2D LiDAR](https://github.com/FarrukhAijaz/3D-Mapping-using-2d-LiDAR)** — ROS 2 pipeline reaching 99% mapping accuracy and 90% navigation success against static, negative and dynamic obstacles.
- **[RISC-V RV32I Core](https://github.com/FarrukhAijaz/RISCV-RV32I-Architecture)** · **[ARM Processor Designs](https://github.com/FarrukhAijaz/Single-Cycle-Multi-Cycle-and-Pipeline-ARM-Based-Processor-Design)** · **[VGA on FPGA](https://github.com/FarrukhAijaz/VGA-Interface-Design-on-FPGA)** · **[ARM Assembly LED Driver](https://github.com/FarrukhAijaz/LED-Drive-Based-System-using-TM4CGH123-MCU)** — Verilog/VHDL and bare-metal work.

---

## 💼 Experience

**Embedded Software Engineer — ADAS/AD & Connectivity** · Ford Otosan · Dec 2024–Present
Software component architectures and mode managers for adaptive cruise, lane-centring and speed-assist features. Built internal model-based verification tooling that cut development and verification cycle time by ~95% through automated architecture generation, static analysis and CI/CD-driven code generation. Now working across telematics — MQTT, cellular control, diagnostics — and owning requirements engineering and formal reviews across the V-cycle.

**Embedded Software Engineer, R&D — Power Electronics & Motor Control** · Beko Global · Apr 2023–Mar 2024
Real-time motor control in C for inverter platforms (+15% reliability, −20% debug time). Field-Oriented Control with field weakening for BLDC motors in MATLAB/Simulink — 30% higher efficiency at high RPM.

---

## 🛠️ Tech stack

**Building with**
`Python` `C` `C++` `Embedded C` `SQL` · `LangChain` `LangGraph` `n8n` `Ollama` `FastAPI` · `Qdrant` `pgvector` `Neo4j` `PostgreSQL` · `RAGAS` `Langfuse` · `Docker` `Git` `GitHub Actions` `Azure DevOps` `Linux` · `MATLAB/Simulink` `ROS 2` `AUTOSAR Classic` `FreeRTOS` `CAN/UDS`

**Exploring**
`PyTorch` `Hugging Face` `LoRA/QLoRA fine-tuning` · `TensorFlow Lite Micro` `CMSIS-NN` `ONNX Runtime` `TensorRT` · `Kubernetes` `AWS Bedrock / Azure AI` · NPU & DSP architectures

<!-- TODO: move anything you can defend in an interview up to "Building with".
     Anything you can't should stay in "Exploring" — an inconsistency between this
     list and your CV is the first thing a sharp interviewer will probe. -->

---

## 🤝 Open to collaborating on

- Open-source **RAG / agent tooling** — retrieval quality, evaluation harnesses, observability
- **Edge AI & TinyML** for automotive or industrial use cases
- **Embedded deployment tooling** — improving the Python/PyTorch → C++ target workflow
- **ADAS/AD** middleware and perception pipelines

## 📫 Reach me

[Email](mailto:farrukhajaz1@gmail.com) · [LinkedIn](https://www.linkedin.com/in/syed-muhammad-farrukh-aijaz-289b72175/) · Ankara, Turkey

<!--
NOTES TO SELF — do not publish these, they're HTML comments so they stay invisible, but tidy up anyway.

1. REPO LINKS: replace every TODO-repo-link. If the AI repos are private, make at least
   three public — a CV pointing at a profile with no AI work is worse than no link.
2. PIN SIX REPOS, ordered for the roles you're targeting. Set the About blurb + topics
   on each; GitHub search indexes them.
3. PER PINNED REPO: Mermaid architecture diagram, results table with real numbers,
   demo GIF, "design decisions & trade-offs" section, working `docker compose up`.
4. CONFIDENTIALITY: this file deliberately contains NO internal programme codenames,
   feature names or module names. Keep it that way here, in repo READMEs, and in
   commit messages. Drop the 95% figure if you'd rather not publish it at all.
5. Keep the stack list in sync with the CV.
-->
