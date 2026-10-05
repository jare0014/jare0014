# Hi, I'm Alex Jarecki 👋

> **Local verification review (2026-10-04):** Feature documentation does not establish measured performance, production readiness or compliance. Marked claims require primary evidence before public reuse. This local review has not been published.

### Software Engineer | Scientific Computing & Systems Automation

I connect healthcare operations, data integration, and software engineering through Obsidian tools, clinical-data projects, and scientific computing.

Start with **[Health Connect](https://github.com/jare0014/obsidian-health-connect)** for desktop health dashboards, **[HL7 NL-to-SQL](https://github.com/jare0014/hl7-nl-to-sql)** for clinical-data exploration, and **[Schedule Assistant](https://github.com/jare0014/schedule-assistant-focus-timer)** for daily planning.

---

## 🚀 Featured Portfolio & Engineering Work

### 🔬 Computational Physics & Dynamical Systems

#### 🌌 [Chaos Dashboard](https://github.com/jare0014/chaos-dashboard)
*Interactive computational physics playground for simulating deterministic chaos and gravitational dynamics.*
* **Physics Engine:** Models chaotic multi-body systems, Lagrangian mechanics (Double Pendulum), and stochastic polymers.
* **Tech Stack:** Python, NumPy, SciPy (`DOP853` integrator), Matplotlib, Plotly, Streamlit.
* **Engineering Highlights:**
  * Resolved stroboscopic aliasing artifacts by decoupling dynamic temporal rendering steps from physics engine calculations.
  * Stabilized close-proximity gravitational encounters by implementing numerical softening factors ($\epsilon$) to prevent floating-point rounding errors and artificial energy creation.
* **Live Demo:** [Chaos Dashboard Streamlit App](https://chaos-dashboard-khpbj6y6jeedqurug9j6m4.streamlit.app/)

---

### 📈 Quantitative Finance & Algorithmic Trading

#### 📈 Quant Algorithmic Trading Engine *(Proprietary)*
*Deployable algorithmic trading analysis, portfolio performance tracker, and automated market scan suite with Robinhood integration.*
* **Tech Stack:** Python, Robinhood Node Bridge, EOD Historical Data, SQLite Data Lake, NumPy, Matplotlib, Windows Task Scheduler, VBScript.
* **Engineering Highlights:**
> **UNVERIFIED PORTFOLIO CLAIM (2026-10-04):**   * **Vectorized NumPy Pricing (100x Speedup):** Re-engineered EOD price slicing and technical indicator math using raw pre-loaded NumPy arrays, reducing 6-year daily rebalancing simulations from 6+ minutes to under 25 seconds.
> **UNVERIFIED PORTFOLIO CLAIM (2026-10-04):**   * **Headless Task Execution:** Converted intraday market scans to 100% invisible background VBScript execution wrappers (`mode 0`), eliminating desktop Command Prompt popups during active trading hours.
  * **Staggered Liquidity Reserve & PDT Guard:** Enforces 50% liquidity preservation rules and automated Pattern Day Trader guardrails.

---

### 🩺 Healthcare AI & Clinical Data Systems

#### 🩺 [HL7 NL-to-SQL Clinical Data Engine](https://github.com/jare0014/hl7-nl-to-sql)
*Secure clinical natural language to SQL translator, observation pipeline, and RAG search dashboard.*
* **Tech Stack:** Python, Streamlit, ChromaDB Vector Store, SQLite, Tailscale, Google Gemini API, Ollama (`qwen2.5-coder:7b`).
* **Engineering Highlights:**
  * **Interactive Streamlit Web Dashboard:** Built a standalone clinical search web app (`streamlit_app.py`) featuring instant natural language queries, RAG synonym resolution, and Plotly observation analytics.
  * **ChromaDB Vector Synonym Mapper:** Vector-indexed term mapper inside ChromaDB that fuzzy-corrects medical terminology and normalizes LOINC/SNOMED test codes before query execution.
> **UNVERIFIED PORTFOLIO CLAIM (2026-10-04):**   * **Privacy-Preserving Network Architecture:** Designed an isolated WireGuard (Tailscale) network bridge to execute local inference calls securely without transferring clinical patient data to third-party public clouds.

#### 🏃 [Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect)
*Desktop Obsidian health charts from daily notes, optional Google Health cloud sync, and Apple Health JSON exports.*
* **Tech Stack:** TypeScript, Obsidian API, Google OAuth, Markdown, and SVG charts.
* **Engineering Highlights:**
  * Automated background synchronization pipeline importing Sleep, HRV, Readiness, and Step metrics directly into local Markdown frontmatter.
  * Configurable dashboard cards and formulas; cloud sync is optional and uses Google APIs.
  * **Try it:** [Account-free sample-data walkthrough](https://github.com/jare0014/obsidian-health-connect/blob/main/docs/TRY-THE-DASHBOARD.md). Desktop-only beta; no direct Android Health Connect reader.

---

### 🧠 Personal Data Engineering & AI Systems Infrastructure

#### 🧠 [Always-On Memory Agent](https://github.com/jare0014/always-on-memory-agent-obsidian)
*Always-on personal memory and intelligence system powered by Google ADK multi-agent orchestrator, Gemini 3.5 Flash-Lite, and a native Obsidian Desktop Plugin.*
* **Tech Stack:** Python, Google ADK (Agent Development Kit), Gemini 3.5 Flash-Lite, SQLite Vector DB, TypeScript (Obsidian API), Windows Credential Manager.
* **Architecture Note:** Independent desktop integration adapted from open-source memory architecture samples in the Google Cloud Generative AI Repository.
* **Engineering Highlights:**
  * **Native UI (visual outcome requires a recorded check):** Engineered a custom native `obsidian.ItemView` side panel (`MemoryAgentView`) with explicit inline `cssText` DOM styling, eliminating raw Dataview JS code rendering flashes.
> **UNVERIFIED PORTFOLIO CLAIM (2026-10-04):**   * **Keychain Ingestion:** Implemented OS SecretStorage-based runtime injection. Complete plaintext elimination and hardware backing remain unverified.
  * **Background Folder Watching & Auto-Crawl:** Monitors vault inbox directories and automatically runs a background vault crawl sweep 5 seconds after launch to index modified notes.

#### 📓 [Obsidian Knowledge Pipeline](https://github.com/jare0014/obsidian-knowledge-pipeline)
*Automated AI-powered note classification, web scraping, and summarization pipeline for local knowledge graphs.*
* **Tech Stack:** JavaScript (Obsidian API), Python (`BeautifulSoup`, `re`), Google Gemini API, Ollama (Local LLM), NotebookLM CLI.
* **Engineering Highlights:**
  * Developed a regex-based **Unicode Math Bridge** that dynamically translates LaTeX math syntax (e.g. `$$x^T Ax$$` $\rightarrow$ `xᵀ Ax`) to native Unicode, preventing rendering crashes in Mermaid.js mind maps.
  * Implemented a dynamic **NotebookLM Local Executable Resolver** that parses Python's `sys.executable` path to execute virtual-environment binaries on Windows without global environment dependencies.
  * Integrated an HTTP **Podcast Audio Server** (`podcast_server.py`) that dynamically streams generated MP3s directly to media scrubbers.

#### 📥 [Google Keep Sync & OS Keychain Migration](https://github.com/jare0014/google-keep-sync)
*Secure ingestion pipeline syncing Google Keep notes to a local relationship-driven Markdown vault.*
* **Tech Stack:** Python (`gkeepapi`, `keyring`), JavaScript, Windows Credential Manager / macOS Keychain.
* **Engineering Highlights:**
> **UNVERIFIED PORTFOLIO CLAIM (2026-10-04):**   * Implemented a stateless OAuth token write-back mechanism that passes refreshed credentials strictly via memory environment variables and OS keychains, keeping active session keys entirely off the disk at rest.

#### ⚡ [Schedule Assistant & Focus Triage Console](https://github.com/jare0014/schedule-assistant-focus-timer)
*Timeblocked calendar dashboard and task triage engine aggregating Google Calendar, Google Tasks, and Todoist with bidirectional sync.*
* **Tech Stack:** Node.js, Todoist API, Google Tasks API, Tkinter, Gemini API.
* **Engineering Highlights:**
  * Handled Electron renderer thread blocks by wrapping API validation queries in an asynchronous `Promise.race` wrapper, enforcing graceful network timeouts.

#### 📊 [Omni-Logger Telemetry Engine](https://github.com/jare0014/omni-logger)
*Multimodal health dashboard, Bluetooth sync interface, and Git commit log aggregator plugin.*
* **Tech Stack:** Python (`Bleak` BLE, OCR, Fitbit REST API), JavaScript (Obsidian API), Node.js `child_process`.
* **Engineering Highlights:**
  * Developed an interactive **Bluetooth Pairing Wizard** inside the Obsidian interface that manages local `Bleak` clients, unlocks secure BLE peripheral challenge-response handshakes, and logs device telemetry (HRV, metrics).
  * Safely parallelizes native `git log` CLI fetches across multiple disconnected local repositories using asynchronous `Promise.all` executions without blocking the Obsidian Electron UI thread.

---

## 🛠️ Technical Toolkit

* **Languages:** Python, TypeScript, JavaScript (ES6+), Node.js, HTML5/CSS3, SQL, PowerShell
* **Scientific Computing:** NumPy, SciPy, Matplotlib, SymPy, Plotly, Streamlit
* **AI & API Integration:** Google Gemini API, Ollama, Google Health API v4, Todoist Sync, Fitbit REST API
* **Security & Systems:** Windows Credential Manager / macOS Keychain, Python `keyring`, Virtual Environments
