# Kusmus AI — Applied AI & Intelligent Systems

**Fronting humanity's evolution to hybrid intelligence.**

Kusmus AI is developed within **Kusmus Communications Nigeria Limited**. Its current product direction is a private, offline-first, mobile AI experience built around human augmentation, user control and resource-efficient local intelligence.

> **Repository status:** This repository contains selected work from an earlier backend stage of Kusmus. It is a historical/public backend snapshot, not a complete or authoritative representation of the current Android application. Some integrations and components described in older files have since been removed. See [docs/current-product-state.md](docs/current-product-state.md) for the confirmed current product direction.

---

## Current Product Direction

The current workstation implementation differs from parts of the older backend architecture:

- Federated Hive has been removed.
- Speech-to-text (STT) has been removed.
- Third-party hosted model/API integrations have been removed.
- Cloud compute, where used, is intended to run on infrastructure controlled and self-hosted by the user.
- The Python execution server has been sandboxed.
- Long conversation histories were previously constrained on-device because of computational and latency costs; this was a resource-management trade-off rather than a deliberate omission of conversational continuity.

Kusmus is also investigating more efficient local inference. GGUF-compatible runtime support is a research direction, not a claim that a custom Kusmus inference engine has already been built or validated.

---

## Selected Backend Work in This Repository

The following projects describe capabilities represented in this repository's earlier backend work. Their presence here should not be taken as proof that every component or integration remains active in the current Android product.

### Tax Compliance Intelligence Agent

An AI-assisted research experience for exploring Nigerian tax information and working with tax-related documents.

**Engineering areas represented:** Python, Flask, document processing, retrieval-augmented generation (RAG), PostgreSQL and vector retrieval.

### Deep Research Agent

A research-oriented AI capability designed to help investigate questions and organise information into structured outputs.

**Engineering areas represented:** Python backend engineering, language-model integration, workflow orchestration and context engineering.

### Market Sentinel

An AI-assisted market-information capability focused on retrieving and interpreting relevant market developments.

**Engineering areas represented:** Backend service integration, data retrieval, Python and AI-assisted analysis.

### Document Intelligence & RAG

A document knowledge capability covering extraction, retrieval and context-grounded question answering.

**Engineering areas represented:** Embeddings, vector retrieval, PostgreSQL/Supabase and document processing.

---

## Engineering Experience Represented

| Area | Technologies / capabilities |
|---|---|
| Backend engineering | Python and Flask |
| API development | Backend endpoints and service integration |
| Agentic systems | Task-oriented AI workflows |
| RAG | Retrieval-augmented document question answering |
| Data layer | PostgreSQL and Supabase |
| Document processing | PDF extraction and document analysis |
| Real-time applications | Flask-SocketIO in the earlier backend |

Older files may reference integrations such as Google Gemini. Those references describe the historical backend snapshot and must not be interpreted as current product dependencies.

---

## Engineering Philosophy

**Practical problem-solving** — Build around identifiable user needs, not technology for its own sake.

**Human augmentation** — Develop AI companions that support human judgement and professional work.

**Privacy and user control** — Minimise dependence on externally hosted AI services and keep infrastructure choices in users' hands.

**Resource-aware engineering** — Treat latency, memory, compute, battery use and offline reliability as first-class design constraints.

**Continuous experimentation** — Evaluate models and engineering approaches against real product requirements and target hardware.

---

## Research Direction

Kusmus is exploring how capable AI systems can operate privately and locally, including:

- Local language-model inference.
- Offline-first and mobile AI execution.
- Private knowledge retrieval.
- Agentic workflows and tool execution.
- Efficient context and conversation management.
- GGUF-compatible inference-runtime research.

The current research framing is:

**“Breaking the Intelligence Barrier: Towards Universal, Offline, Agentic Hybrid Intelligence.”**

These research areas are not all claims of completed product functionality. Performance and compatibility must be validated on target devices.

---

## About Kusmus

**Kusmus Communications Nigeria Limited** works across software engineering, technology training and private intelligence systems.

- Website: [kusmus.org](https://kusmus.org)
- GitHub: [github.com/pwoprurho](https://github.com/pwoprurho)
- This repository: [kusmus-v1-backend](https://github.com/pwoprurho/kusmus-v1-backend)

---

## Portfolio Scope & Disclosure

This repository is a selected public engineering snapshot, not a complete technical specification, security assessment or independent performance benchmark. It intentionally excludes credentials, private datasets, proprietary prompts, internal business rules and sensitive deployment details.

Before changing runtime behaviour, security boundaries or application architecture, verify the relevant current source files and test on the target Android device.

---

**Kusmus AI**  
*Applied AI. Practical engineering. Human-centred intelligence.*
