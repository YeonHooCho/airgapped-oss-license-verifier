# Air-Gapped Hybrid Open-Source License Compliance Verification System

> **Encouragement Award — 2026 HUSS-Anchor Smart City Forum AI Knowledge Service Startup Contest**  
> **7th Place out of 24 Teams — 2026 University Capstone Design Competition**  
> **Conference Paper — 2026 ICT Platform Society (ICTPS) Winter Conference**  
> A 4-tier on-premise Software Composition Analysis (SCA) pipeline designed for air-gapped environments (0.00 KB external network traffic), combining deterministic AST parsing and offline dependency lookup with harness-guarded local LLM inference.

---

## Overview & Problem Statement
- **Security & Cost Bottlenecks:** Commercial SCA tools (e.g., Black Duck, Snyk) require high licensing fees, while cloud-based LLM APIs introduce proprietary source code leakage risks in air-gapped enterprise or defense networks.
- **Hybrid Two-Track Solution:** This system decouples deterministic package dependency lookup (**Track 1**) from semantic license header inference (**Track 2**), cross-referencing both against the German **OSADL** compatibility matrix to detect license compatibility conflicts locally.

## Repository Structure

```text
├── license-client/     # [Tier 1] React dashboard (file upload, AST/code viewer, OSADL conflict & SBOM/PDF reports)
├── license-server/     # [Tier 2] Java Spring Boot backend (asynchronous orchestration & REST API gateway)
└── capstone/           # [Tier 3·4] Python FastAPI engine, Tree-sitter AST parser, harness guardrails & Ollama client
    ├── main.py             # FastAPI analysis server entrypoint
    ├── code_window.py      # Top-50-line source header slicing preprocessor (92.4% token reduction)
    ├── rule_judge.py       # Rule-first fast path for standard LICENSE files & SPDX tags
    ├── license_db.py       # High-speed offline SQLite dependency lookup module
    ├── license_compat.py   # German OSADL 119x119 compatibility matrix evaluator
    ├── llm_client.py       # Local Ollama inference client (loopback-bound)
    ├── harness_config.py   # Decoding parameters (temperature=0.0) & guardrail settings
    ├── harness_prompts.py  # Delimiter-isolated prompt templates against injection
    ├── harness_schemas.py  # Structured output schema definitions
    ├── license_refs/       # SPDX, ScanCode, and OSADL reference rule sets
    └── harness_checks/     # Schema validation and pre-flight harness logs
```

> **Note on Offline Dependency Database:** The `deps.dev`-derived SQLite database (`packages.sqlite3`, ~2.58 GB covering 14.37M package records) is excluded due to GitHub's file size limit. For local execution, place the file at `capstone/license_data/packages.sqlite3`.

## System Architecture (4-Tier Pipeline)
1. **Tier 1 — Presentation (`license-client` / React):** Built with Ant Design and Recharts to visualize compliance risk scores, inspect file-level AST/header evidence, and export **SPDX 2.3 SBOM (JSON/CSV)** and audit PDF reports.
2. **Tier 2 — Application (`license-server` / Java Spring Boot):** Manages asynchronous multi-file analysis queues, 120s read-timeout handling, and REST communication between the UI and Python analysis engine.
3. **Tier 3 — Analysis Engine (`capstone` / Python FastAPI & Tree-sitter):**
   - **Track 1 (Deterministic Static & DB Lookup):** Extracts external imports across Python, Java, JavaScript, and C using Tree-sitter incremental AST parsing, querying the 14.37M-record offline SQLite database in 1–3 ms.
   - **Track 2 (Harness Guardrails & 2-Pass Inheritance):** Slices the top 50 lines of unstructured source headers (reducing input tokens by 92.4%) and enforces `temperature=0.0` decoding. Output guardrails verify SPDX 740 catalog alignment and exact quote existence in the source text, isolating uncertain files as `Unknown` before propagating root directory licenses via a 2-Pass inheritance engine.
   - **OSADL Matrix & Context-Aware Risk Scoring:** Evaluates bidirectional compatibility (`OK`, `RISK`, `CONFLICT`, `REVIEW`) across the 119×119 OSADL matrix weighted by distribution intent (commercial, internal, or open-source).
4. **Tier 4 — Local LLM (`Ollama` / `qwen2.5-coder:7b`):** Runs strictly on localhost loopback (`127.0.0.1`) for zero external data transmission.

## Key Engineering Benchmarks
- **Iterative Architecture Progression:** Improved single-language prototype accuracy from **39.0% to 83.8%** (Dataset 1, 320 files) via header slicing and deterministic decoding, before scaling to **93.3% multilingual accuracy** across 30 real-world open-source projects (Dataset 2, 386 files in Python, Java, JavaScript, and C; **96.7%** risk-family alignment and **99.5%** SPDX compliance).
- **Large-Scale Stress Benchmark:** Executed a 5-hour 1-minute continuous local inference stress test across **100 projects (170 directories, 2,074 files, 1,838 LLM calls)** with **zero OOM or timeout failures**, achieving **99.4% (169/170)** directory-level identification.
- **Hallucination Control & Conflict Detection:** Blocked **109 potential misclassifications** on unlabeled files via harness cross-validation, resolved **1,650 sub-files** through 2-Pass inheritance (reducing `Unknown` files by 72.7%), mapped **84.6%** of external dependencies, and identified **69 compatibility issues** (26 `CONFLICT`, 43 `RISK`).

## Tech Stack
- **Frontend:** React, Ant Design, Recharts
- **Backend:** Java, Spring Boot
- **Analysis & AI Engine:** Python, FastAPI, Tree-sitter AST, Ollama (`qwen2.5-coder:7b`)
- **Database & Standards:** SQLite (`deps.dev` 14.37M records), SPDX v2.3, German OSADL Matrix

## Team (Team L.A.W)
- **YeonHoo Cho (Team Lead):** System architecture design, backend/AI pipeline integration, and large-scale benchmark evaluation
- **KangMin Song:** Frontend dashboard development and UX/UI design
- **JiWoon Yang:** AI inference pipeline and core license analysis engine development
- **Advisor:** Prof. KiSeop Noh
