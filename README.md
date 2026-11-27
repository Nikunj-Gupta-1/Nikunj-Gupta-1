# Hi, I'm Nikunj Gupta 👋

### AI Agents & LLMs • Cybersecurity & VAPT • Distributed Systems & ML

Final-year **B.E. Computer Science** (Minor in **Data Science**, `CGPA: 8.6 / 10.0`, graduating **Jul 2027**) at **BITS Pilani, Dubai Campus**. I build systems at the intersection of **Autonomous AI** and **Cybersecurity** — spanning zero-framework ReAct coding/security agents, grounded financial & audit RAG with local DLP gatekeepers, enterprise VAPT automation across **1,000+ servers**, offline biometric/vision desktop engines, and **2.0 Gbps** real-time DDoS threat detection pipelines.

[![Portfolio & AI Agent](https://img.shields.io/badge/Command--Center%20Portfolio-v3.0%20(21%20Systems)-0ea5e9?style=flat-square&logo=github)](https://nikunj-gupta.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nikunj%20Gupta-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/nikunj-gupta-242630279)
[![Email](https://img.shields.io/badge/Email-nikunj0123%40outlook.com-0078D4?style=flat-square&logo=microsoftoutlook)](mailto:nikunj0123@outlook.com)

---

## 📄 Resumes (Role-Tailored Public Tracks)

Privacy-sanitized PDFs tailored across my three core engineering tracks live directly in [`./resumes/`](./resumes):

| Resume Track | Primary Focus | Download |
| :--- | :--- | :--- |
| **AI Agents, LLMs & Data Science** | Zero-framework 3-agent runtime, grounded RAG & DLP security, TrustGate neuro-symbolic LLM vulnerability benchmarks, dense retrieval, and ML threat pipelines | [`Nikunj_Gupta_AI_Data_Resume.pdf`](./resumes/Nikunj_Gupta_AI_Data_Resume.pdf) |
| **Cybersecurity, VAPT & AI Security** | Jio Platforms VAPT (`1,000+` servers), OSINT ASM + local LLM copilot, multi-source CVE/NVD pipelines, `miniSOC` Wazuh/OpenSearch lab, IoT NIDS, and PFS E2EE | [`Nikunj_Gupta_Cybersecurity_General_Resume.pdf`](./resumes/Nikunj_Gupta_Cybersecurity_General_Resume.pdf) |
| **Distributed Systems, ML & Software Engineering** | `2.0 Gbps` Linux `AF_XDP` + Kafka DDoS pipeline (`73ms` SLA), offline VLM/ArcFace media engine, `RoomFrame v1` IoT protocol, robotics IK, and LALR(1) C compiler | [`Nikunj_Gupta_Software_Systems_Resume.pdf`](./resumes/Nikunj_Gupta_Software_Systems_Resume.pdf) |

> Explore the interactive animated showcase at **[nikunj-gupta.netlify.app](https://nikunj-gupta.netlify.app)** or query all 21 indexed systems via **`nikunj-agent`** inside [`nikunj-portfolio`](https://github.com/Nikunj-Gupta-1/nikunj-portfolio).

---

## 💼 Experience & International Research

| Role | Organization | Period | Key Impact |
| :--- | :--- | :--- | :--- |
| **VAPT & Infrastructure Analytics Intern** | **Jio Platforms Limited (JPL)** — Mumbai | May 2026 – Jul 2026 | Automated daily Tenable Nessus compliance scans across **1,000+ enterprise servers** (75,000+ server fleet); analyzed Trend Micro alerts; conducted internal API VAPT (Burp Suite, Metasploit) and audited Docker/Kubernetes base image signatures & RBAC policies. |
| **Computer Vision & Robotics Research Intern (HIP Fellow)** | **Hiroshima University** — Japan | Jul 2026 | Selected for the competitive Hiroshima University Internship Program; engineered a **30+ FPS** MediaPipe 3D pose & hand-gesture teleoperation pipeline driving multi-joint arms in CoppeliaSim via Inverse Kinematics (`<50ms` latency). |
| **Software & ML Intern (Network Threat Detection)** | **Leo Technosoft LLC** — Pune | Jun 2025 – Aug 2025 | Architected a **2.0 Gbps** Linux `AF_XDP` + Apache Kafka + gRPC/FastAPI DDoS pipeline (`73ms` median latency vs. `200ms` SLA) with a **99.2%** accuracy soft-voting ensemble (`180k+` flows) and `-20%` memory stateful flow eviction. |
| **Lab Teaching Assistant (CS F212 DBMS & CS F213 OOP)** | **BITS Pilani, Dubai Campus** | Sep 2025 – Jun 2026 | Mentored **90+ undergraduates** across two semesters in relational schema optimization, ACID transactions, automated SQLite lab grading, and Java/C++ OOP design patterns. |

---

## 🚀 Engineering Projects

### 01 // AI Agents, LLMs & AI Security

| Project | Stack & Highlights | Repository |
| :--- | :--- | :--- |
| **Autonomous Local Multi-Agent Coding Assistant (`local-agent`)** | Zero-framework 3-agent runtime (`PlannerAgent`, `ExecutorAgent`, `CriticAgent` via `CollaborationBus`), 2-tier `PromptClassifier` (`DIRECT` vs. `PLAN`), hybrid BM25 + vector SQLite RAG with `[MEM-...]` citations, Gemini / NVIDIA NIM / Ollama / LM Studio streaming, CustomTkinter & Flask SSE GUIs, and Pre-Execution + Safe/Auto/Strict HITL gates | [`Nikunj-Gupta-1/local-agent`](https://github.com/Nikunj-Gupta-1/local-agent) |
| **Evidence-Grounded AI Accounting Document Assistant** | Deterministic `Decimal` (`ROUND_HALF_UP`) audit engine, 8-pass table + 2x Tesseract OCR ingestion into WAL SQLite, `all-MiniLM-L6-v2` hybrid RAG, pre-flight local DLP gatekeeper, and `[S#]` citation verifier (`11/11` integration tests) | [`Nikunj-Gupta-1/accounting-document-assistant`](https://github.com/Nikunj-Gupta-1/accounting-document-assistant) |
| **AI Support Ticket Triage & Safe Reply Pipeline** | Replayable 11-stage Gemini + Pydantic v2 state machine, dynamic JSON schema loading, 2-tier self-healing parser, `0.65` human-review confidence gate, and SHA-256 JSONL audit logs | [`Nikunj-Gupta-1/ticket-triage-pipeline`](https://github.com/Nikunj-Gupta-1/ticket-triage-pipeline) |
| **AQI-Forecast: Urban Air Quality LSTM + HERE Traffic API** | 2-layer PyTorch LSTM (`24h` sequence window) fusing pollution time-series with live HERE Traffic `jamFactor` telemetry in a Streamlit simulator | [`Nikunj-Gupta-1/aqi-forecast-lstm`](https://github.com/Nikunj-Gupta-1/aqi-forecast-lstm) |
| **TrustGate: Evidence-Removal Sensitivity Tester & Neuro-Symbolic Engine** | Propositional vulnerability benchmark (`I ∧ V ∧ R`) over `864` trials & `7` 2026 frontier models, local Apple MLX `TrustGate-3B-LoRA` (`0.0%` un-gated UPR, `100.0%` CDR), 2-agent debate, AST reachability scanner (`1,475` files), 4-tab Web Studio & VS Code extension (`58/58` tests) | 🔒 *Private Coursework Repo* |
| **LLM Coursework: RPG Codex, Campus RAG & THA 3 Multi-Agent Eval** | `384-d` `all-MiniLM-L6-v2` pure linear-algebra semantic retrieval engine (`135` items, `<1ms` ranking), Campus Services RAG assistant, and THA 3 6-page Typst technical report + 5/5 live Ollama agentic evaluation suite (`local-agent`) | 🔒 *Private Coursework Repo* |

### 02 // Cybersecurity, VAPT & Threat Intelligence

| Project | Stack & Highlights | Repository |
| :--- | :--- | :--- |
| **Autonomous Attack Surface Manager & 'Friday' AI Copilot** | Orchestrates 11 OSINT CLI tools (`subfinder`, `naabu`, `nuclei`, `nmap`, `katana`) with interactive HTML5 Canvas physics attack-surface graph & local Ollama security copilot (`100%` finding detection on `pentest-ground.com`) | [`Nikunj-Gupta-1/Attack-Surface-Management-AIO`](https://github.com/Nikunj-Gupta-1/Attack-Surface-Management-AIO) |
| **Cybersecurity Threat & CVE Normalization Pipeline** | Multi-source NVD, MITRE, CISA KEV, and OSV feed ingestion, CPE normalization, and PostgreSQL/SQLite telemetry bridge for attack-surface correlation | [`Nikunj-Gupta-1/Database_MultiTool`](https://github.com/Nikunj-Gupta-1/Database_MultiTool) |
| **Multi-Class IoT Network Intrusion Detection System** | 7-class NIDS trained across `264,925` consolidated `CIC-IoT-DIAD2024` flow records (80 features); benchmarks CNN-LSTM vs. 300-tree XGBoost (`0.98` DoS / `0.89` DDoS F1, `~50ms` CPU inference) | [`Nikunj-Gupta-1/iot-multiclass-nids`](https://github.com/Nikunj-Gupta-1/iot-multiclass-nids) |
| **Network Intrusion Pattern Analysis (NIPA) Ensemble** | Hybrid `Random Forest + XGBoost` stacked with Logistic Regression (5-fold CV) on `CICIoT2023` (`33` attack types across `105` devices) using ANOVA F-test (`46 → 30` features) and leakage-free SMOTE | [`Nikunj-Gupta-1/nipa-network-intrusion-analysis`](https://github.com/Nikunj-Gupta-1/nipa-network-intrusion-analysis) |
| **ChatApp: E2EE Peer-to-Peer Cryptographic Suite** | Desktop GUI, Flask/Socket.IO Web UI & CLI sharing RSA-2048 signed Ephemeral Diffie-Hellman (Perfect Forward Secrecy), Encrypt-then-MAC (`AES-256-CBC` + `HMAC-SHA256`), anti-replay counters, and adaptive dummy padding | [`Nikunj-Gupta-1/ChatApp`](https://github.com/Nikunj-Gupta-1/ChatApp) |
| **NetWatch: Live System & Socket Security Auditor** | Real-time FastAPI + SQLite network diagnostic dashboard mapping TCP/UDP sockets to PIDs via `lsof`, `/proc/net`, and `psutil` (`<2%` CPU, `<50 MB` RAM, 72h rolling snapshot pruner) | [`Nikunj-Gupta-1/Netwatch-Port-Dashboard`](https://github.com/Nikunj-Gupta-1/Netwatch-Port-Dashboard) |
| **miniSOC: AI-Assisted Security Operations Center Lab** | Isolated 2-VM VirtualBox SOC lab (Wazuh 4.14 All-in-One + OpenSearch + Windows Sysmon), 4 reversible safe attack simulations, NIST Incident Report template, and zero-dependency Python OpenRouter AI alert explainer (`--live`, SHA-256 cache, `$0.00` `--dry-run`, `10/10` tests) | [`Nikunj-Gupta-1/miniSOC`](https://github.com/Nikunj-Gupta-1/miniSOC) |
| **Docker & Kubernetes DevSecOps Mastery Guide** | Container isolation, multi-stage image hardening, Kubernetes RBAC auditing, network policies, and production security runbooks | [`Nikunj-Gupta-1/docker-kubernetes-mastery`](https://github.com/Nikunj-Gupta-1/docker-kubernetes-mastery) |

### 03 // Distributed Systems, Edge AI & Robotics

| Project | Stack & Highlights | Repository |
| :--- | :--- | :--- |
| **Memory Setup: Local Media Intelligence & Offline Museum** | 100% offline 5-stage Python pipeline & PyWebView Control Center Studio with magic-byte sniffing, SHA-256 dedup, 3D ECEF `cKDTree` `15k`-city geocoding, `512-d` ArcFace BLAS clustering, `<2.5 GB` RAM Moondream VLM, SQLite FTS5, HTTP `206` video museum & Tailscale/Cloudflare password-gated Remote Share (`44` offline tests) | [`Nikunj-Gupta-1/memory-setup`](https://github.com/Nikunj-Gupta-1/memory-setup) |
| **PS-1 Distributed Real-Time DDoS Detection Pipeline** | Production edge capture (`2.0 Gbps` Linux `AF_XDP`), 5-tuple stateful flow manager (`300s` eviction), Apache Kafka streaming, gRPC/FastAPI server & RF+XGBoost+LightGBM soft-voting ensemble (`73ms` SLA, `99.2%` acc) | [`Nikunj-Gupta-1/PS1-distributed-ddos-detection`](https://github.com/Nikunj-Gupta-1/PS1-distributed-ddos-detection) |
| **PS-1 Monolithic Real-Time DDoS Detector** | Single-node Scapy live packet sniffer, 28-feature bidirectional flow extractor, and local Random Forest inference engine on `CIC-DDoS2019` | [`Nikunj-Gupta-1/PS1-monolithic-ddos-detection`](https://github.com/Nikunj-Gupta-1/PS1-monolithic-ddos-detection) |
| **PS-1 Network Intrusion & Sniffing Experiments** | Progressive cybersecurity ML experiments (RF, XGBoost, LightGBM, stacking) and early Scapy packet-capture foundations | [`Nikunj-Gupta-1/PS1-coursework-experiments`](https://github.com/Nikunj-Gupta-1/PS1-coursework-experiments) |
| **Healthcare Risk Prediction Dashboard** | Standalone Streamlit web app & ROC-AUC ML risk pipeline built on synthetic medical records | [`Nikunj-Gupta-1/healthcare-prediction`](https://github.com/Nikunj-Gupta-1/healthcare-prediction) |
| **Vision-Guided Robotic Teleoperation (HIP Japan)** | `30+ FPS` MediaPipe 3D pose & gesture controller driving CoppeliaSim multi-joint manipulators via Inverse Kinematics + P-control (`<50ms` IPC latency) | 🔒 *Private Research Repo* |
| **Portable Smart Room IoT & `RoomFrame v1` (`RFv1`) Binary Protocol** | Retrofit edge automation + 18-byte `RFv1` v4.3.0 custom binary protocol (`-98.07%` idle traffic, `65,534` device addresses), RFC 8439 ChaCha20-Poly1305 AEAD, Direct Mac BLE audio bridge, dark-glassmorphic dashboard + local Mac speaker fallback, 3D CAD renders & IEEE conference papers (`24/24` tests) | 🔒 *Private Coursework Repo* |

### 04 // Compilers, Full-Stack & Developer Utilities

| Project | Stack & Highlights | Repository |
| :--- | :--- | :--- |
| **PLY-Based C-Subset Optimizing Compiler** | 6-phase compiler: PLY Lexer, LALR(1) + FIRST/FOLLOW Shift-Reduce parser, scoped `SymbolTable`, Three-Address Code (TAC) quadruples, Constant Folding + Dead-Code Elimination, and virtual register assembly | [`Nikunj-Gupta-1/Compiler-Creation`](https://github.com/Nikunj-Gupta-1/Compiler-Creation) |
| **Command-Center Portfolio & Serverless AI Agent (`v3.0`)** | Animated Vite + React 19 + Tailwind CSS v4 + Motion Bento UI with visual project covers, tabbed modal inspector, skill provenance links, and floating `⌘K` multi-tier serverless/local-RAG chatbot (`Gemini 2.5`, `NVIDIA NIM`, `localAgentFallback`) indexing `21` systems (`9/9` passing) | [`Nikunj-Gupta-1/nikunj-portfolio`](https://github.com/Nikunj-Gupta-1/nikunj-portfolio) |
| **Digital Scotland Yard (Multiplayer Tabletop Engine)** | Next.js 16 + React 19 + Socket.io 4 adaptation with `60 FPS` HTML5 Canvas maps (London, Paris, NY), server-side zero-cheat state redaction, BFS evasive AI, collaborative whiteboards, and Web Audio synth | [`Nikunj-Gupta-1/scotland-yard`](https://github.com/Nikunj-Gupta-1/scotland-yard) |
| **Next Class: Desktop & macOS Status Bar Timetable** | Sun Valley Tkinter GUI + dock-free macOS status bar bundle (`rumps` / `py2app`) with live class countdowns & 15-minute native notifications | [`Nikunj-Gupta-1/menubar-timetable-app`](https://github.com/Nikunj-Gupta-1/menubar-timetable-app) |
| **GestureDeck (MediaPipe Hand-Gesture Control)** | Real-time webcam hand-landmark recognition & gesture action dispatcher | [`Nikunj-Gupta-1/gesturedeck`](https://github.com/Nikunj-Gupta-1/gesturedeck) |
| **Python gRPC + Protobuf Microservice** | High-throughput RPC microservice skeleton using compiled Protocol Buffer stubs on port `50051` | [`Nikunj-Gupta-1/gRPC-test`](https://github.com/Nikunj-Gupta-1/gRPC-test) |

---

## 🛠️ Technical Stack

- **AI Agents & LLMs:** ReAct Loops & Tool Sandboxing, Context Window Masking, Pydantic v2 Structured Outputs, Hybrid RAG & SQLite FTS5, Local DLP Guardrails, Google Gemini API, NVIDIA NIM (`Nemotron 3 Ultra`), Ollama (`Moondream`, `Gemma`, `Qwen`), Sentence-Transformers
- **Cybersecurity & VAPT:** Tenable Nessus, Burp Suite, Metasploit, Trend Micro SIEM, OSINT (`subfinder`, `naabu`, `nuclei`, `nmap`, `katana`), CVE/NVD/MITRE/CISA KEV Pipelines, `RSA-2048`, Ephemeral Diffie-Hellman (PFS), `AES-256-CBC` + `HMAC-SHA256`, Docker/Kubernetes RBAC Auditing
- **ML, DL & Computer Vision:** PyTorch (LSTM / DNN), XGBoost, LightGBM, Scikit-learn Stacked Ensembles, InsightFace ArcFace (`512-d`), OpenCV 4, MediaPipe, CoppeliaSim IK, Tesseract OCR, `pdfplumber`, `SciPy` (`cKDTree`), `SMOTE`, ANOVA F-Test
- **Systems, Backend & Web:** Python 3.12 (Advanced), Linux `AF_XDP` / `AF_PACKET`, Apache Kafka, gRPC & Protobuf, FastAPI, Flask, PyWebView, PostgreSQL, SQLite (WAL / FTS5), PLY (Lex-Yacc), Raspberry Pi / ESP32 / BLE / MQTT, TypeScript / React / Next.js

---

## 🏆 Certifications & Leadership

- **Google Cybersecurity Professional Certificate** — Coursera (2025)
- **Cybersecurity For Beginners** — IBM (2024)
- **Hiroshima University International Internship Program (HIP — Japan)** — Selected fellow for robotics & computer vision research
- **COP28 United Nations Assembly Attendee (Dubai)** — Observer on critical infrastructure protection, energy systems & technology policy
- **ACM Student Chapter Hackathons (BITS Pilani Dubai)** — Built and pitched software & security prototypes to industry panels
