<div align="center">

# Armando J. Freitas

**AI Innovation Architect · Telecom & Software Engineer**

*15+ years building robust, scalable, and high-quality software*

[![Portfolio](https://img.shields.io/badge/Portfolio-armandofreitas.dev-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://armandofreitas.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-armandojf25-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/armandojf25/)
[![Email](https://img.shields.io/badge/Email-admin@armandofreitas.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:admin@armandofreitas.dev)

</div>

---

### About me

AI Innovation Architect at **Singular Bank** (Madrid, Spain), where I design and implement agentic AI systems, ML pipelines, and LLM integrations for banking digital transformation. Previously Software Engineering Manager leading full-stack and Salesforce teams for 6 years at the same organization.

Passionate about creating products that solve real problems - from enterprise banking platforms to consumer mobile apps used by parents around the world.

**Currently:**
- Building AOS, an agent orchestration system in Rust and Python
- Contributing to Rust open source projects
- Expanding Lullovi to new markets

---

## Featured Projects

### Lullovi - Baby Tracker & Log

> Complete baby tracking ecosystem with a mobile app in **16 languages** across **102 countries**, Deep Learning-powered cry detection, first-year educational guide, and admin dashboard.

<div align="center">

[![Website](https://img.shields.io/badge/Website-lullovi.com-8B6F47?style=for-the-badge&logo=safari&logoColor=white)](https://lullovi.com)
[![App Store](https://img.shields.io/badge/App_Store-Download-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/us/app/lullovi-baby-tracker-log/id6760706971)
[![Google Play](https://img.shields.io/badge/Google_Play-Download-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.lullov)

</div>

A full-stack platform comprising:
- **Mobile app** - Flutter (iOS, Android, Apple Watch) with voice logging, offline support, and real-time family sync
- **Backend** - Rust/Axum API with PostgreSQL, pgvector semantic cache, HMAC-SHA256 auth, AES-256-GCM PII encryption
- **Deep Learning** - cry detection service + nap prediction
- **Infrastructure** - Docker Compose, Traefik reverse proxy, NATS JetStream messaging, Nginx, Cloudflare, Ubuntu Server on IONOS VPS
- **Security** - Rate limiting, HSTS, CSP headers, Play Integrity, App Attest
- **Services** - RevenueCat subscriptions, Shorebird OTA updates, FCM push notifications, Mixpanel analytics, Sender.net transactional email
- **Web** - Promotional landing page, React 19 admin dashboard, educational guide site
- **Testing** - k6 load testing, AWS SageMaker

<details>
<summary><b>Tech Stack</b></summary>
<br>

| Layer | Technologies |
|---|---|
| **Mobile** | Flutter, Dart, Bloc, GoRouter, Dio, SpeechToText, Apple Watch |
| **Backend** | Rust, Axum, Tokio, PostgreSQL, pgvector, deadpool-postgres |
| **ML/AI** | TensorFlow, YAMNet, Amazon Chronos 2, FastAPI, NumPy, Pandas |
| **Infra** | Docker Compose, Traefik v3, NATS JetStream, Nginx, Cloudflare |
| **Server** | Ubuntu Server, IONOS VPS, Bash automation |
| **Security** | HMAC-SHA256, AES-256-GCM, Argon2, JWT, TOTP, Rate Limiting, HSTS/CSP |
| **Services** | RevenueCat, Shorebird, FCM, Mixpanel, Sender.net, Apple/Google OAuth |
| **Frontend** | React 19, Vite, Zustand, Recharts, TanStack Query |
| **Testing** | k6, AWS, SageMaker |

</details>

---

### Codazzy - Infrastructure Monitoring

> Real-time infrastructure monitoring system with ML-powered predictions and AI-generated reports.

Full-stack monitoring built with **Rust/Axum** backend and **Next.js 15** dashboard. Features real-time metric collection via lightweight agents, time-series storage with InfluxDB, and ML anomaly prediction using Amazon Chronos 2. Includes automatic network topology discovery via SNMP, WebSocket streaming, and OpenAI integration for intelligent report generation. Supports GPU acceleration.

<details>
<summary><b>Tech Stack</b></summary>
<br>

`Rust` · `Axum` · `Next.js 15` · `React 19` · `TypeScript` · `PostgreSQL` · `InfluxDB` · `Docker` · `Amazon Chronos 2` · `OpenAI` · `WebSockets` · `SNMP`

</details>

---

### AOS - Agent Orchestration System *(in progress)*

> Agent orchestration system built with Rust and Python. Multi-provider LLM support, NATS JetStream messaging, PostgreSQL checkpointing, MCP server, WASM plugin system, and eval-driven development.

A polyglot architecture where Rust handles the high-performance gateway, worker sidecars, and plugin runtime, while Python powers the LangGraph-based agent orchestration. Features hot-swappable specialist agents via NATS service discovery, counterfactual replay for debugging, and a React Flow dashboard for real-time visualization.

<details>
<summary><b>Tech Stack</b></summary>
<br>

| Layer | Technologies |
|---|---|
| **Gateway** | Rust, Axum, Tonic, Tower (REST, gRPC, SSE, WebSocket, MCP) |
| **Orchestration** | Python, LangGraph, OpenAI, Anthropic, Ollama |
| **Messaging** | NATS JetStream, KV, Pub/Sub |
| **Persistence** | PostgreSQL, ChromaDB |
| **Plugins** | WebAssembly (Wasmtime, WASI) |
| **Observability** | OpenTelemetry, Langfuse |
| **Frontend** | React 19, Next.js, React Flow, Streamlit |

</details>

---

### TaskGenerativeTracker

> Native task management application for Ubuntu 24.04 with AI-powered documentation generation.

Desktop GTK4/libadwaita application that allows creating tasks, tracking time, and generating implementation plans, test plans, and rollback plans in PDF and JSON formats. Includes Jira integration via a Chrome extension.

<details>
<summary><b>Tech Stack</b></summary>
<br>

`Python` · `GTK4` · `libadwaita` · `SQLite` · `WebSockets`

</details>

---

### 🌐 Portfolio - armandofreitas.dev

> Modern personal portfolio with background videos, smooth transitions, and multi-language support.

[![Live](https://img.shields.io/badge/Live-armandofreitas.dev-000000?style=flat-square&logo=vercel&logoColor=white)](https://armandofreitas.dev)

<details>
<summary><b>Tech Stack</b></summary>
<br>

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Framer Motion`

</details>

---

<div align="center">

### Tech I work with

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

</div>

---

<div align="center">
<sub>Madrid, Spain · <a href="https://armandofreitas.dev">armandofreitas.dev</a></sub>
</div>
