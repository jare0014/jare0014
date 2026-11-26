# Hi, I'm Alex Jarecki 👋

### Healthcare Implementation | Clinical Systems & Full-Stack Automation

I bridge **10+ years of frontline clinical operations and Health Information Systems (HIS) experience**—EHR rollouts, HIE onboarding, staff training, technical SOP authoring, and HIPAA / Release of Information (ROI) compliance—with **hands-on Python, TypeScript, HL7/FHIR, and SQLite engineering**.

### 🌟 Featured Projects

| Project | Domain | Summary |
| :--- | :--- | :--- |
| **[Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)** | Clinical Interoperability & Operations | Containerized MLLP / HL7 v2.5.1-to-FHIR R4 pipeline (Mirth Connect 4.5.2 + HAPI FHIR JPA), C-CDA XML specialty pre-visit sweeper, FastAPI clinical desktop & HIE wire simulator (`:8086`), and Minnesota Statute § 144.292 SQLite WAL ROI engine. |
| **[Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect)** | Cross-Platform Health Telemetry (`v1.0.0-beta.18`) | Privacy-first Desktop & Mobile (`isDesktopOnly: false`) Obsidian plugin syncing Sleep, HRV, Workouts, Hydration, and Nutrition via Google Health v4 OAuth and watched-folder JSON drops with bidirectional workout reconciliation and zero-dependency SVG charts. |
| **[Chaos Dashboard](https://github.com/jare0014/chaos-dashboard)** | Computational Physics & Interactive Visualization | Modular Streamlit application simulating three-body orbital mechanics (`DOP853`), vectorized Mandelbrot fractals, double pendulums (`RK45`), and 3D stochastic polymer growth ([Live Streamlit App](https://chaos-dashboard-khpbj6y6jeedqurug9j6m4.streamlit.app/), free-tier cold start ~15s). |

---

## 🩺 Healthcare Implementation & Clinical Systems

### 🏥 [Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)
*Containerized clinical integration sandbox, specialty intake & pre-visit scheduling suite, and HIM Release of Information (ROI) platform.*

* **Tech Stack:** Python, FastAPI, NextGen (Mirth) Connect 4.5.2, HAPI FHIR R4 JPA, Java (`DeployBridgeChannels.java`), Rhino JS / E4X, `xml.etree.ElementTree`, SQLite (`WAL` + foreign keys), Local Ollama / TF-IDF, Docker Compose, Pytest.
* **Key Capabilities:**
  * **MLLP-to-FHIR R4 Channels (`channels/`, `scripts/transformers/`):** Frames synthetic HL7 v2.5.1 `ADT^A01`/`A08` (Port `6661`) and `ORU^R01` (Port `6662`) messages with MLLP (`0x0B..0x1C0D`), converts `PID`/`PV1` and `OBR`/`OBX` segments into FHIR R4 `Patient` and LOINC-coded `Observation` resources with critical panic flags (`HH`/`LL`/`HU`), includes an in-engine `ER7Serializer` fallback and E4X `XMLList` iteration fix, and returns synchronous `MSA|AA`/`AE`/`AR` acknowledgments.
  * **Clinical Desktop Portal, Orders & Mock HIE (`app/`, Host Port `8086`):** FastAPI clinical portal (`St. Jude EHR` / `St. Jude Neurology Clinic` sandbox data) providing patient banners, LOINC lab flowsheets, `Patient → Order → Attached Result` diagnostics tracking, encounter document viewers, and a 1-click MLLP HIE Wire Simulator with an audit ledger.
  * **C-CDA Pre-Visit Sweeper & Loopback-Restricted Vector Store (`scripts/`):** Parses Continuity of Care Documents (`ccda_parser.py`), applies deterministic neurology subspecialty rules (`provider_filter.py`), stages 2-business-day QIE pre-visit chart-prep drafts (`/scheduling`), integrates an OAuth 2.0 adapter for the athenahealth athenaOne Preview REST Sandbox (`195900`), and enforces strict `urllib.parse.urlparse` loopback hostname validation (`localhost`, `127.0.0.1`, `::1`) in `local_vector_indexer.py`.
  * **Minnesota Statute § 144.292 ROI & Subpoena Engine (`/roi`, `scripts/roi/`):** Concurrent SQLite WAL schema tracking statutory 30-day and 15-day urgency tiers, legal subpoena holds, Subd. 6 & HIPAA electronic fee rules (including complimentary patient/continuity-of-care waivers and configurable clinic fee schedules with statutory ceiling clamping), and disclosure audit logs.
  * **Verification:** Covered by an offline `pytest` suite across MLLP framing, mock TCP socket exchange, C-CDA parsing, loopback firewall checks, FastAPI portal routes, scheduling sweeps, and ROI fee/deadline rules.

---

## ⚙️ Full-Stack Automation, Biometrics & Knowledge Systems

### 🏃 [Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect) (`v1.0.0-beta.18`)
*Privacy-first Obsidian plugin for **Desktop and Mobile (`isDesktopOnly: false`)** that syncs and visualizes Sleep, HRV, Readiness, Workouts, Hydration, and Nutrition in daily notes.*

* **Tech Stack:** TypeScript, Obsidian API (`requestUrl`, `vault.adapter`, `SecretStorage`), Google Health REST API v4 (OAuth 2.0), Zero-Dependency SVG Charts, `node --test`.
* **Key Capabilities:**
  * **Cross-Platform OAuth & Sync Guardrails:** Runs on Windows, macOS, Linux, iOS, and Android using `requestUrl`, per-vault scoped Keychain `SecretStorage`, `MobileOAuthModal` for mobile redirect authorization, and a single-device auto-sync ownership guard to prevent simultaneous multi-device write conflicts.
  * **Bidirectional Workout Reconciliation & Activity Hub:** Cross-references local daily note workouts against Google Health sessions using `±5m` duration and category matching to avoid duplicate entries, alongside a unified modal for quick logging Nutrition, Workouts, Mindfulness, and Sleep.
  * **Offline Watched-Folder Ingestion & Formula Engine:** Watches a vault drop folder for Apple Health / Garmin JSON exports via `vault.adapter`, renders theme-aware SVG sparklines and grouped bar charts, and evaluates custom formulas with sliding lookback windows (`rolling_max`, `rolling_min`, `rolling_avg`, `rolling_sum`) and `_prev` / `_yesterday` variables.

---

## 🔬 Scientific Computing & Additional Systems

### 🌌 [Chaos Dashboard](https://github.com/jare0014/chaos-dashboard)
*Interactive computational physics playground for simulating deterministic chaos, orbital mechanics, and fractal geometry ([Live Streamlit App](https://chaos-dashboard-khpbj6y6jeedqurug9j6m4.streamlit.app/), free-tier Streamlit Cloud; may take ~15s to wake).*

* **Tech Stack:** Python, NumPy, SciPy (`DOP853` / `RK45`), Matplotlib, Plotly, Streamlit, Pytest.
* **Key Capabilities:**
  * Decomposes numerical solvers (`simulations/`) from modular Streamlit UI handlers (`dashboard/modes/`) across four interactive physics modules: **Three-Body Orbit** (`DOP853` integration with gravitational softening and Lyapunov/energy diagnostics), **Mandelbrot Set** (vectorized NumPy broadcasting + data sonification explorer), **Double Pendulum** (`RK45`), and **Stochastic Polymer Growth** (3D self-avoiding random walk).

---

## 🛠️ Technical Toolkit

* **Clinical Systems & Healthcare Standards:** HL7 v2.5.1 (`ADT`, `ORU`), MLLP Framing & `MSA` ACKs, NextGen (Mirth) Connect 4.5.2, Qvera Interface Engine (QIE workflow & training), HL7 C-CDA R2.1 XML, FHIR R4 (`Patient`, `Observation`), LOINC / RxNorm, EpicCare Link & Care Everywhere, AthenaPractice, SmartPACS / DICOM, MN Statute § 144.292 ROI Compliance
* **Languages & Frameworks:** Python, TypeScript, JavaScript (ES6+), SQL (SQLite FTS5 / WAL), FastAPI, Kotlin (Jetpack Compose / Wear OS), Streamlit, HTML5/CSS3, PowerShell
* **Data, Retrieval & Automation:** SQLite Vector & FTS5, FastEmbed (ONNX), Reciprocal Rank Fusion (RRF), Google Health REST v4, OAuth 2.0, Docker Compose, Pytest, Vitest, PyInstaller, OS Keychain (`SecretStorage` / `keyring`)
