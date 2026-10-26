# Hi, I'm Alex Jarecki 👋

### Software Engineer | Clinical Data Interoperability, Agentic Systems & Scientific Computing

I build deterministic healthcare data bridges, local-first multi-agent memory and PKM pipelines, quantified-self telemetry tools, and scientific computing simulations.

Start with **[Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)** for HL7 v2 / C-CDA / FHIR R4 clinical interoperability, **[Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect)** (`v1.0.0-beta.18`) for desktop health dashboards and bidirectional workout sync, **[Always-On Memory Agent](https://github.com/jare0014/always-on-memory-agent-obsidian)** for hybrid semantic + hypergraph retrieval, and **[Schedule Assistant & Focus Timer](https://github.com/jare0014/schedule-assistant-focus-timer)** for cross-platform daily planning and Wear OS focus tracking.

---

## 🚀 Engineering Portfolio by Pillar

### 1. 🩺 Healthcare Interoperability & Clinical Operations

#### 🏥 [Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)
*Containerized MLLP/HL7 v2.5.1-to-FHIR R4 clinical integration pipeline, C-CDA XML specialty RAG staging engine, and FastAPI AthenaPractice clinical portal.*
* **Tech Stack:** Python, NextGen (Mirth) Connect 4.5.2, HAPI FHIR R4 JPA, Java (`DeployBridgeChannels.java`), Rhino JS / E4X, `xml.etree.ElementTree`, FastAPI, SQLite, Local Ollama, Docker Compose (`30/30` offline unit & portal tests passing).
* **Engineering Highlights:**
  * **Containerized MLLP-to-FHIR R4 Channels:** Ingests HL7 v2.5.1 `ADT^A01` (Port `6661`) and `ORU^R01` (Port `6662`) messages framed with MLLP (`0x0B..0x1C0D`), applies an in-engine `ER7Serializer` fallback and E4X `XMLList` iteration fix, and routes `Patient` and LOINC-coded `Observation` resources with critical panic flags (`HH`/`LL`/`HU`) into HAPI FHIR JPA (`:8082`).
  * **C-CDA XML Parser, Specialty Filter & Strict Loopback Guard (`scripts/`):** Parses Continuity of Care Documents (`ccda_parser.py`), applies deterministic neurology subspecialty rules (`provider_filter.py` for MS CSF LOINCs, headache CGRP/triptans, and epilepsy ASMs/EEGs), and enforces `urllib.parse.urlparse` loopback hostname validation (`localhost`, `127.0.0.1`, `::1`) in `local_vector_indexer.py` (`CIB-EGRESS-20261004`).
  * **AthenaPractice Clinical Portal & HIE Wire Simulator (`app/`):** FastAPI clinical desktop (`:8086`) rendering patient banners, LOINC lab flowsheets, and a 1-click MLLP HIE Wire Simulator with an immutable `MSA|AA` ACK audit ledger.

#### 🤖 [Athena Operations Automator](https://github.com/jare0014/athena-ops-automator)
*Healthcare operations automation suite for AthenaOne FHIR R4 / REST APIs, C-CDA specialty chart prep, and Minnesota Statute § 144.292 Release of Information (ROI) & Subpoena compliance.*
* **Tech Stack:** Python (`httpx`, `pydantic`, `python-dotenv`), Athenahealth FHIR R4 & Proprietary v1 REST API, SQLite (`WAL` mode + `foreign_keys = ON`), Pytest (`19/19` unit tests passing).
* **Engineering Highlights:**
  * **AthenaOne OAuth 2.0 & Intake Auditor (`src/auth.py`, `src/intake.py`, `src/documents.py`):** Authenticates against Athenahealth Preview Sandbox (`Practice ID 195900`) and audits appointment schedules, insurance eligibility, and unreviewed faxed referrals.
  * **Minnesota Statute § 144.292 ROI & Subpoena Compliance Engine (`src/roi_db.py`):** Event-sourced SQLite WAL engine (`roi_tracker.db`) enforcing statutory fee caps (`$0.00` patient portals/continuity of care, `$10.00` flat disability appeal cap, `$22.02` + `$1.64/pg` commercial tier), 30-day statutory deadlines, 14-day legal subpoena objection holds, and immutable `compliance_audit_log` entries (`14/14` statutory tests passing).
  * **C-CDA Specialty Chart Prep Bridge (`src/chart_prep_bridge.py`):** Routes inbound Athena referral packages through local C-CDA parsing and subspecialty preference filtering (`5/5` auth, intake, and bridge tests passing).

#### 📇 Referring Provider Directory & NPI Verification Suite
*Standalone zero-dependency Windows desktop application (`PyInstaller` `.exe`), multi-threaded HTTP/JSON server, and SQLite FTS5 search engine reconciling 24,232 clinic Word records against 52,371 Athena/CPS EMR records.*
* **Tech Stack:** Python, SQLite3 (FTS5 + WAL mode), HTML5/CSS3/Vanilla JS, Win32 Kernel API (`ctypes`), PyInstaller, Pytest (`10/10` unit tests passing).
* **Engineering Highlights:**
  * **Cross-Source Reconciliation & Sub-20ms Citrix Search:** Reconciles 24,232 legacy `ADDWORD.docx` entries against 52,371 Athena/CPS CSV rows (`10,584` matched records, `9,700` linked NPIs, `1,303` fax divergence warnings) and overrides `BaseHTTPRequestHandler.address_string` to bypass Windows reverse-DNS timeouts in Citrix sessions.
  * **CPS 15-Field Copy Drawer, Regional HIM Routing & Win32 Lifecycle:** Provides a 1-to-1 Centricity/Athena Practice *"New Referring Provider"* copy modal, 6,147-clinic regional health system HIM fax routing (HealthPartners, Allina, Fairview, Mayo), and native Win32 `CreateToolhelp32Snapshot` / `TerminateProcess` + HTML5 `pagehide` beacon shutdown.

---

### 2. 🧠 Agentic PKM & Hybrid Memory Infrastructure

#### 🧠 [Always-On Memory Agent](https://github.com/jare0014/always-on-memory-agent-obsidian)
*Always-on personal memory, codebase indexer, and knowledge graph service powered by Google ADK, local ONNX embeddings, and a native Obsidian Desktop Plugin.*
* **Tech Stack:** Python, Google ADK, FastEmbed (`BAAI/bge-small-en-v1.5` ONNX), SQLite (FTS5 + Vector + Bipartite Hypergraph), TypeScript / JavaScript (Obsidian API, HTML5 2D Canvas 3D Projection).
* **Engineering Highlights:**
  * **3-Way Reciprocal Rank Fusion (RRF) & Bipartite Role-Aware Hypergraph:** Combines dense ONNX vector similarity, SQLite FTS5 BM25 lexical search, and bipartite hypergraph traversal (`51,468` vertices, `213,389` role-annotated incidence edges) across vault notes.
  * **Syntax-Aware Codebase Indexer (`/search-code`):** Indexes 9,500+ AST/symbol-bounded code chunks across 22 local repositories with incremental SHA-256 content-hash deduplication.
  * **Interactive 3D Celestial SVD Globe (`MemoryAgentView`):** Native Obsidian `ItemView` rendering a 4-level hierarchical community graph (`L3`–`L0`) projected onto a 3D sphere via custom HTML5 2D Canvas quaternion rotation and perspective depth-sorting with real-time pathfinding and zero Dataview flicker.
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
  * Decoupled physics integration timesteps from frame rendering to eliminate stroboscopic aliasing and added gravitational softening (`ε`) and Lyapunov energy-drift diagnostics (`10⁻³ J` threshold).

#### 🎬 Explainer Studio & Demo Studio
*Programmatic mathematical animation pipeline (`Manim Community v0.21.0` + `Edge-TTS` neural narration in `pipeline/render_explainer.py` with automated `ffprobe` duration lockstep padding) and config-driven Playwright + FFmpeg screencast studio.*

---

## 🛠️ Technical Toolkit

* **Languages:** Python, TypeScript, JavaScript (ES6+), SQL (SQLite FTS5 / PostgreSQL), Kotlin, C#, HTML5/CSS3, PowerShell
* **Healthcare & Standards:** HL7 v2.5.1 (`ADT`, `ORU`), HL7 C-CDA R2.1 XML, FHIR R4 (`Patient`, `Observation`, `DocumentReference`), Mirth Connect 4.5, LOINC / RxNorm, MN Statute § 144.292 ROI Compliance, HIPAA Safe Harbor De-Identification
* **AI, Retrieval & Data:** Google ADK, FastEmbed (ONNX), SQLite FTS5 + Vector Stores, Reciprocal Rank Fusion (RRF), Bipartite Hypergraphs, Google Gemini API, Local Ollama (`qwen2.5`, `gemma3`)
* **Scientific & Systems:** NumPy, SciPy, NetworkX, Manim, FastAPI, Docker, Playwright, PyInstaller, OS Keychain (`SecretStorage` / `keyring`)

