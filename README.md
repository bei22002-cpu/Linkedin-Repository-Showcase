# John Beimfohr — Project Portfolio

> A curated showcase of the projects I have designed, architected, and built — demonstrating full-stack, AI/ML, medical-tech, and platform engineering skills.

---

## 🗂 Table of Contents

- [Projects](#-projects)
  - [🏥 Medical Interface Module](#-medical-interface-module)
  - [🤖 NorthStar AI Platform](#-northstar-ai-platform)
  - [🌐 NorthStar Consulting Website](#-northstar-consulting-website)
  - [🧬 Cellular Signal Substrate](#-cellular-signal-substrate)
- [Skills Summary](#-skills-summary)
- [Connect](#-connect)

---

## 🚀 Projects

---

### 🏥 Medical Interface Module

**Repository:** [JohnBeimfohrMedicalInterfaceModule](https://github.com/bei22002-cpu/JohnBeimfohrMedicalInterfacemoduel)

An interactive **3-D cardiology exam-room visualization** platform built for clinical and educational settings. Renders real patient encounter meshes from DICOM/GLB pipelines and supports live scene presets (normal cycle, LAD stenosis, PCI, TAVR). Ships with a fully offline demo mode so clinicians can explore without a network connection.

**Key Features**
- Real-time 3-D heart rendering with scene-preset switching (LAD Stenosis → PCI → TAVR)
- Offline-capable demo tour using bundled GLB encounter mesh
- DICOM / 3-D mesh ingestion pipeline (`workspace/` bundles included)
- Fleet device API for MDM management of clinical devices
- `medviz3d` MVP module for reusable medical visualisation components

**Tech Stack**

| Layer | Technology |
|-------|-----------|
| Frontend | React · TypeScript · Vite |
| 3-D Rendering | Three.js |
| Backend Services | Python (FastAPI-style microservices) |
| Imaging Pipeline | DICOM / mesh conversion scripts |
| Infrastructure | Docker · Docker Compose |
| Package Manager | npm |

---

### 🤖 NorthStar AI Platform

**Repository:** [northstar-platform](https://github.com/bei22002-cpu/northstar-platform)

A **modular, AI-driven consulting platform** built across six incremental phases. The platform automates lead discovery, scores and classifies prospects, manages a fleet of specialised AI engines, handles autonomous funding strategy, and rewards user engagement — all from a mobile-responsive React frontend backed by a FastAPI REST API and PostgreSQL.

**Key Features**
- **Phase 1 – Auth:** JWT access + refresh tokens, bcrypt password hashing, register/login/refresh endpoints
- **Phase 2 – Lead Engine:** SerpAPI-powered public web scraping, rule-based scoring (0–100), Hot/Warm/Cold classification
- **Phase 3 – Outreach Engine:** AI-personalised messages with tone selection, human-approval safety gate, follow-up generator
- **Phase 4 – AI Engine Collaboration & Funding:** Multi-engine registry, inter-engine messaging protocol, autonomous funding identification (grants, sponsorships, partnerships, crowdfunding), token burn-rate analysis, research insights, business idea submission + AI analysis, reward leaderboard
- **Phase 5+ (planned):** Market intelligence, competitor insights, cloud deployment (Render / Fly.io)

**Tech Stack**

| Layer | Technology |
|-------|-----------|
| Backend API | FastAPI · Python 3.11+ |
| ORM | SQLAlchemy |
| Database | PostgreSQL |
| Auth | python-jose (JWT HS256) · passlib[bcrypt] |
| External Search | SerpAPI (public web only) |
| HTTP Client | httpx |
| Frontend | React · TypeScript · Vite |
| Containerisation | Docker · Docker Compose |
| Agent Versions | agent_v1 → agent_v5 iteration history |

**Architecture Highlights**
- Clean separation of `models / schemas / services / api` layers
- All automation is **human-approved** — no automated message sending
- Secrets managed via `.env`; never hardcoded
- Full REST API with 40+ documented endpoints across 7 routers

---

### 🌐 NorthStar Consulting Website

**Repository:** [business](https://github.com/bei22002-cpu/business)

The **production marketing site** for NorthStar Consulting. Features an interactive AI chatbot that guides visitors through a consultation intake questionnaire, pre-fills a contact form, and submits leads to NorthStar via a Netlify serverless function that sends email notifications — all without a traditional backend server.

**Key Features**
- Conversational chatbot intake flow that pre-fills the consultation form
- Serverless lead submission via Netlify Functions (`submit-lead.js`)
- Gmail SMTP email notifications on new lead submission
- Falls back gracefully to `mailto:` if serverless is unavailable
- Deployable to Netlify (serverless) **or** GitHub Pages (static-only)

**Tech Stack**

| Layer | Technology |
|-------|-----------|
| Frontend | HTML · CSS · JavaScript |
| Serverless Functions | Netlify Functions (Node.js) |
| Email | Nodemailer · Gmail SMTP |
| CI/CD | Netlify auto-deploy on push |
| Config | `netlify.toml` · `site-config.js` |

---

### 🧬 Cellular Signal Substrate

**Repository:** [cellular-signal-substrate](https://github.com/bei22002-cpu/cellular-signal-substrate)

A **deterministic cellular AI simulation** that models emergent behaviour across four advanced phases: tissue formation, meta-control loops, predictive modelling, and counterfactual scenario analysis. Built as a single, self-contained Python application with a Tkinter GUI — no external ML framework required.

**Key Features**
- Phase 6 — Tissue simulation: cells aggregate into tissue-like structures
- Phase 7 — Meta-control: higher-order loops govern cell behaviour policies
- Phase 8 — Prediction: cells anticipate future states using internal models
- Phase 9 — Counterfactual scenarios: "what if" branching simulations
- Fully deterministic — reproducible runs with a fixed seed
- Interactive Tkinter GUI for real-time observation

**Tech Stack**

| Layer | Technology |
|-------|-----------|
| Language | Python 3 |
| GUI | Tkinter |
| Paradigm | Deterministic cellular automata / agent-based modelling |

---

## 🛠 Skills Summary

| Domain | Technologies |
|--------|-------------|
| **Frontend** | React · TypeScript · Vite · Three.js · HTML/CSS · JavaScript |
| **Backend** | FastAPI · Python · Node.js · SQLAlchemy · REST API design |
| **Databases** | PostgreSQL |
| **Auth & Security** | JWT (HS256) · bcrypt · environment-variable secret management |
| **AI / Simulation** | Agent-based modelling · lead scoring · AI engine orchestration · cellular automata |
| **Medical Tech** | 3-D medical rendering · DICOM pipeline · GLB mesh handling · Three.js |
| **DevOps / Infra** | Docker · Docker Compose · Netlify · serverless functions · GitHub Actions |
| **Data & APIs** | SerpAPI integration · REST API design · Pydantic schemas · httpx |

---

## 🔗 Connect

| | |
|-|-|
| **GitHub** | [github.com/bei22002-cpu](https://github.com/bei22002-cpu) |

---

*All projects listed here were designed and built by John Beimfohr.*
