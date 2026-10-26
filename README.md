# Hi, I'm Alex Jarecki 👋

### Software Engineer | Clinical Data Interoperability, Agentic Systems & Scientific Computing

I build deterministic healthcare data bridges, local-first multi-agent memory and PKM pipelines, quantified-self telemetry tools, and scientific computing simulations.

Start with **[Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)** for HL7 v2 / C-CDA / FHIR R4 clinical interoperability, **[Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect)** (`v1.0.0-beta.18`) for desktop health dashboards and bidirectional workout sync, **[Always-On Memory Agent](https://github.com/jare0014/always-on-memory-agent-obsidian)** for hybrid semantic + hypergraph retrieval, and **[Schedule Assistant & Focus Timer](https://github.com/jare0014/schedule-assistant-focus-timer)** for cross-platform daily planning and Wear OS focus tracking.

---

## 🚀 Engineering Portfolio by Pillar

### 1. 🩺 Healthcare Interoperability & Clinical Operations

#### 🏥 [Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)
*Multi-standard clinical interface engine translating HL7 v2.x (`ADT^A01`, `ORU^R01`) and HL7 C-CDA R2.1 XML documents into FHIR R4 Bundles, backed by a zero-PHI local RAG copilot.*
* **Tech Stack:** Python, Mirth Connect 4.5, HAPI FHIR R4, `hl7apy`, `defusedxml`, FastAPI, ChromaDB, Ollama (`qwen2.5:7b`), Docker Compose, Playwright (`pytest`).
* **Engineering Highlights:**
  * **Multi-Standard Ingestion (`ORU^R01` & C-CDA R2.1):** Parses HL7 v2.x lab messages and `urn:hl7-org:v3` Continuity of Care Documents (`defusedxml`) into FHIR R4 `Patient`, `Condition` (SNOMED CT), `MedicationStatement` (RxNorm), and `Observation` (LOINC) resources (`tests/test_ccda_parser.py`).
  * **Strict Loopback Egress Guard (`local_vector_indexer.py`):** Enforces parsed hostname verification (`urllib.parse.urlparse`) restricting vector indexing and RAG inference calls strictly to `localhost`, `127.0.0.1`, and `::1` (`24/24` unit, C-CDA, and security tests passing).
  * **Idempotent FHIR Transaction Routing & DLQ:** Deterministic `Patient?identifier=` upsert resolution with Dead-Letter Queue (`dlq/`) payload isolation and correlation-ID audit logging.

#### 🤖 [Athena Operations Automator](https://github.com/jare0014/athena-ops-automator)
*Local-first clinical operations desktop assistant and native Chrome MV3 side-panel orchestrator for EHR workflow automation with strict HIPAA Safe Harbor PHI redaction.*
* **Tech Stack:** Python, CustomTkinter, FastAPI, Chrome Extension (Manifest V3), Playwright CDP, SQLite, Pytest (`19/19` tests passing).
* **Engineering Highlights:**
  * **Zero-PHI Outbound Prompt Sanitizer (`phi_sanitizer.py`):** Pre-flight regex and contextual validation layer that strips 18 HIPAA Safe Harbor identifiers (names, DOBs, MRNs, phones, SSNs) into `[REDACTED_*]` tokens before any outbound LLM call (`tests/test_phi_sanitizer.py`).
  * **Scoped Loopback Native Host Bridge:** Bridges a Chrome MV3 Side Panel with a local FastAPI orchestrator over `127.0.0.1:8765`, validating origin headers (`chrome-extension://` and loopback only) and executing dry-run-first clinical form staging.

#### 📇 Referring Provider Directory & NPI Verification Suite
*Standalone Windows desktop application (`PyInstaller` `.exe`), REST API, and SQLite FTS5 search engine indexing 1,700+ regional referring clinicians and facilities.*
* **Tech Stack:** Python, SQLite3 (FTS5 + WAL mode), CMS NPI Registry API (`npiregistry.cms.hhs.gov`), PyInstaller, Pytest (`9/9` tests passing).
* **Engineering Highlights:**
  * **Offline-First FTS5 Directory:** Normalizes fragmented clinic Word/CSV exports and live CMS NPI Registry lookups into a single-file SQLite database (`referring_providers.db`) with sub-millisecond prefix search across provider names, NPIs, specialties, and fax routing numbers.

---

### 2. 🧠 Agentic PKM & Hybrid Memory Infrastructure

#### 🧠 [Always-On Memory Agent](https://github.com/jare0014/always-on-memory-agent-obsidian)
*Always-on personal memory, codebase indexer, and knowledge graph service powered by Google ADK, local ONNX embeddings, and a native Obsidian Desktop Plugin.*
* **Tech Stack:** Python, Google ADK, FastEmbed (`BAAI/bge-small-en-v1.5` ONNX), SQLite (FTS5 + Vector + Bipartite Hypergraph), TypeScript (Obsidian API), Three.js / WebGL.
* **Engineering Highlights:**
  * **3-Way Reciprocal Rank Fusion (RRF) & Bipartite Role-Aware Hypergraph:** Combines dense ONNX vector similarity, SQLite FTS5 BM25 lexical search, and bipartite hypergraph traversal (`51,468` vertices, `213,389` role-annotated incidence edges) across vault notes.
  * **Syntax-Aware Codebase Indexer (`/search-code`):** Indexes 9,500+ AST/symbol-bounded code chunks across 22 local repositories with incremental SHA-256 content-hash deduplication.
  * **Interactive 3D Celestial SVD Globe (`MemoryAgentView`):** Native Obsidian `ItemView` rendering a 4-level hierarchical community graph (`L3`–`L0`) projected onto a 3D sphere with real-time pathfinding and zero Dataview flicker.
  * **OS Keychain Secret Injection:** Retrieves API credentials via Obsidian `SecretStorage` (Windows Credential Manager / macOS Keychain) and injects them into the child server process via environment variables.

#### 📓 [Obsidian Knowledge Pipeline](https://github.com/jare0014/obsidian-knowledge-pipeline)
*Automated research scraping, layout-aware PDF textbook decomposition, Socratic tutoring index, and NotebookLM podcast server for Obsidian.*
* **Tech Stack:** JavaScript (Obsidian API), Python (`pymupdf4llm`, `BeautifulSoup`), Google Gemini API, Ollama, `notebooklm-py`.
* **Engineering Highlights:**
  * **Layout-Aware Textbook Engine & SHA-256 Line-Addressable Tutor (`textbook_tutor_index.py`):** Decomposes multi-chapter textbooks locally via `pymupdf4llm` and builds a line-addressable SQLite FTS5 chapter/heading index for cited Socratic tutoring.
  * **Unicode Math Bridge & Substance Gate:** Translates LaTeX math expressions into Unicode for crash-free Mermaid.js mind maps and enforces a 300-word substance gate with open-access full-text fallback before triggering LLM synthesis.

#### 📥 [Triage Console & Google Keep Sync](https://github.com/jare0014/google-keep-sync)
*Capture-and-triage ETL pipeline syncing Google Keep notes and checklists into structured Obsidian project queues, weekly matrices, and daily logs.*
* **Tech Stack:** Python (`gkeepapi`, `keyring`), JavaScript (Obsidian API), Obsidian `SecretStorage`.
* **Engineering Highlights:**
  * **Interactive Triage Console & Direct Routing:** Routes incoming notes into Project Dev Logs, Weekly Note day headings (`#### YYYY-MM-DD`), nutrition registries, or expense tables while passing refreshed `gkeepapi` tokens back through memory streams to OS keychain storage.

---

### 3. ⌚ Quantified-Self Biometrics & Multi-Device Productivity

#### 🏃 [Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect) (`v1.0.0-beta.18`)
*Privacy-first Obsidian desktop plugin that syncs and visualizes Sleep, HRV, Readiness, Workouts, Hydration, and Nutrition from Google Health v4, Fitbit, Apple Health JSON drops, and daily notes.*
* **Tech Stack:** TypeScript, Obsidian API, Google Health REST API v4 (OAuth 2.0), Zero-Dependency SVG Charts, Vitest (`16/16` unit tests passing).
* **Engineering Highlights:**
  * **Bidirectional Workout Reconciliation & Activity Hub:** Cross-references local daily note workouts against Google Health cloud sessions using ±5m duration and category matching to upload unrecorded local workouts without creating duplicates.
  * **Sliding-Window Formula Engine:** Evaluates multi-day rolling lookback functions (`rolling_max`, `rolling_min`, `rolling_avg`, `rolling_sum`) and single-day `_prev` variables across historical daily note frontmatter in `< 1 ms`.
  * **Try it:** [Account-free sample-data walkthrough](https://github.com/jare0014/obsidian-health-connect/blob/main/docs/TRY-THE-DASHBOARD.md).

#### ⚡ [Schedule Assistant & Focus Timer](https://github.com/jare0014/schedule-assistant-focus-timer)
*Timeblocked calendar dashboard, 7-day interactive habit/task matrix, and Pomodoro focus engine aggregating Google Calendar, Google Tasks, and Todoist with Android and Wear OS companion apps.*
* **Tech Stack:** JavaScript (Obsidian API), Python, Kotlin (Jetpack Compose, Room, Wear OS ProtoLayout), Vitest (`11/11` tests passing).
* **Engineering Highlights:**
  * **Interactive 7-Day Weekly Matrix Engine:** Native Markdown table parser and state cycler (`[ ]` → `[x]` → `[✕]` cancelled) backed by an `mtime`-invalidated read cache and async write mutex to prevent race conditions during rapid clicks.
  * **Promise-Race UI Flow Control & Wear OS Sync:** Wraps external API validation calls in a 2,500ms `Promise.race` timeout guard and synchronizes active Pomodoro countdowns and nested subtask checklists to a Wear OS watch app and tile over local REST + Wearable Data Layer APIs.

#### 📊 [Omni-Logger Telemetry Engine](https://github.com/jare0014/omni-logger)
*Modular desktop telemetry ingestion framework for custom HTTP APIs, Bluetooth BLE peripherals, clipboard OCR screenshots, and multi-repo Git commit logs.*
* **Tech Stack:** JavaScript (Obsidian API), Python (`Bleak` BLE, Pillow), Node.js `child_process`.
* **Engineering Highlights:**
  * **Deterministic Biometric Parser Bypass:** Parses structured health and nutrition JSON payloads through deterministic JavaScript timezone and unit normalizers, reserving LLM extraction strictly for unstructured OCR screenshots and custom APIs.
  * **Untracked Local Hook Architecture (`local-hooks/`):** Isolates personal vault automation hooks in a gitignored `local-hooks/` directory loaded dynamically at runtime so public plugin releases remain clean of personal paths.

---

### 4. 📈 Quantitative Execution & High-Reliability Diagnostics

#### 📈 Quant Algorithmic Trading & Execution Engine *(Proprietary Local Suite)*
*Event-driven market scanner, Level 2 order-book execution engine, lookahead-free walk-forward backtester, and account-aligned shadow replay suite.*
* **Tech Stack:** Python, NumPy, Pandas, SQLite (`WAL` mode), Pytest (`80/80` unit tests passing across 18 test suites).
* **Engineering Highlights:**
  * **Fail-Closed Execution & Stop-Attachment Refusal Guard:** Enforces pre-submit buying-power clamp checks, Regular Trading Hours (RTH) session gates, and fail-closed emergency flatten triggers if a protective stop order fails to attach after fill confirmation.
  * **30s Continuous Depth Collector & Shadow Replay:** Captures 30-second multi-level order-book imbalance snapshots (`imbalance_1`, `imbalance_3`, `imbalance_5`, spread bps) into SQLite (`tiered_continuous`) and runs account-aligned shadow replays with decision-prefix parity diagnostics.
  * **Lookahead-Free Walk-Forward Backtester:** Vectorized NumPy indicator pre-computation paired with strict next-open (`T+1`) execution fill timing, slippage modeling, and 50% staggered liquidity / PDT guardrails.

---

### 5. 🔬 Scientific Computing, Information Geometry & Media Studios

#### 📐 Dynamical Representation Geometry (DRG)
*Computational information geometry research suite investigating coarse-grained Fisher information retention and Ollivier-Ricci curvature on directed and undirected graphs.*
* **Tech Stack:** Python, NumPy, SciPy (`linprog` Wasserstein-1 transport), NetworkX, Pytest (`10/10` verification tests passing).
* **Engineering Highlights:**
  * **Exact Small-Graph Replication & Hypergraph Curvature Protocol:** Independently replicated Parts A/B/C small-graph exact probability transport benchmarks (`SMALL_GRAPH_REPLICATION_20261003.md`) and implemented a 3-way split-step directed hypergraph Ollivier-Ricci curvature (`κ_HORC`) framework with null-model surrogates.

#### 🌌 [Chaos Dashboard](https://github.com/jare0014/chaos-dashboard)
*Interactive computational physics playground for simulating deterministic chaos, orbital mechanics, and fractal geometry ([Live Streamlit App](https://chaos-dashboard-khpbj6y6jeedqurug9j6m4.streamlit.app/)).*
* **Tech Stack:** Python, NumPy, SciPy (`DOP853` 8th-order Runge-Kutta), Matplotlib, Plotly, Streamlit.
* **Engineering Highlights:**
  * Decoupled physics integration timesteps from frame rendering to eliminate stroboscopic aliasing and added gravitational softening ($\epsilon$) and Lyapunov energy-drift diagnostics ($10^{-3}\text{ J}$ threshold).

#### 🎬 Explainer Studio & Demo Studio
*Programmatic mathematical animation pipeline (`Manim Community v0.21.0` + `Edge-TTS` neural narration with automated `ffprobe` duration lockstep verification) and config-driven Playwright + FFmpeg screencast studio.*

---

## 🛠️ Technical Toolkit

* **Languages:** Python, TypeScript, JavaScript (ES6+), SQL (SQLite FTS5 / PostgreSQL), Kotlin, C#, HTML5/CSS3, PowerShell
* **Healthcare & Standards:** HL7 v2.x (`ADT`, `ORU`), HL7 C-CDA R2.1 XML, FHIR R4 (`Patient`, `Condition`, `MedicationStatement`, `Observation`), Mirth Connect, LOINC / SNOMED CT / RxNorm, HIPAA Safe Harbor De-Identification
* **AI, Retrieval & Data:** Google ADK, FastEmbed (ONNX), ChromaDB, Reciprocal Rank Fusion (RRF), Bipartite Hypergraphs, Google Gemini API, Local Ollama (`qwen2.5`, `gemma3`)
* **Scientific & Systems:** NumPy, SciPy, NetworkX, Manim, FastAPI, Docker, Playwright, PyInstaller, OS Keychain (`SecretStorage` / `keyring`)
