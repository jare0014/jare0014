# Hi, I'm Alex Jarecki

I’ve worked in medical records at a neurology clinic since 2015. During our Qvera rollout, I tested how outside records reached our team, wrote the guide we used, and trained coworkers. Outside work, I build tools to explore the same kinds of problems. My Clinical Interface Bridge lets you follow a synthetic lab result all the way into a chart.

## Projects

### [Clinical Interface Bridge](https://github.com/jare0014/clinical-interface-bridge)
A local clinical integration sandbox built with NextGen (Mirth) Connect, HAPI FHIR, FastAPI, and SQLite. You can send synthetic HL7 admission and lab messages, watch them convert into FHIR records and appear in a mock neurology clinic chart, review reconciled outside referrals, and explore pre-visit chart prep alongside Minnesota Statute § 144.292 Release of Information deadline and fee tracking.

- **[Watch the demo video (MP4)](https://github.com/jare0014/clinical-interface-bridge/blob/main/Docs/assets/clinical_interface_bridge_demo.mp4)**

### [Obsidian Health Connect](https://github.com/jare0014/obsidian-health-connect)
A privacy-first Obsidian plugin for desktop and mobile that syncs Sleep, HRV, Workouts, Hydration, and Nutrition into daily notes—either via Google Health OAuth or an offline watched folder for exported health JSON files. You can render theme-aware SVG charts and KPI cards, log meals or workouts directly from Obsidian with duplicate-safe reconciliation, and define custom calculated metrics.

### [Chaos Dashboard](https://github.com/jare0014/chaos-dashboard)
An interactive physics playground built with Python, SciPy, and Streamlit where you can explore deterministic chaos and dynamical systems in your browser: three-body orbits, a vectorized Mandelbrot explorer, a double pendulum, and 3D polymer growth.

- **[Try the live Streamlit app](https://chaos-dashboard-khpbj6y6jeedqurug9j6m4.streamlit.app/)** *(free-tier Streamlit Cloud; may take ~15s to wake)*

## Technical Toolkit

- **Clinical Systems & Standards:** HL7 v2 (`ADT`, `ORU`), FHIR R4, C-CDA, NextGen (Mirth) Connect, Qvera Interface Engine (QIE), LOINC / RxNorm, EpicCare Link & Care Everywhere, AthenaPractice, SmartPACS, Minnesota Statute § 144.292 Release of Information
- **Languages & Frameworks:** Python, TypeScript, JavaScript, SQL (SQLite), FastAPI, Streamlit, Kotlin, PowerShell
- **Infrastructure, APIs & Testing:** Docker Compose, OAuth 2.0, Google Health REST API, Pytest, Vitest
