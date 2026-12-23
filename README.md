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
- Finished [AOS](https://github.com/armandojf25/AOS), a multi-agent orchestration system in Rust + Python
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

### [AOS - Agent Orchestration System](https://github.com/armandojf25/AOS)

> Multi-agent orchestration system — Rust gateway + Python LangGraph agents + NATS JetStream backbone. Works offline with mock LLMs, falls back across providers with circuit breaker, and exposes agents as MCP tools.

Polyglot architecture: Rust (Axum + Tonic) for the API gateway and worker sidecar, Python (LangGraph) for agent intelligence, NATS for task queues, KV state, and real-time events. Includes an eval harness, counterfactual replay, WASM plugin system, human-in-the-loop approvals, and cost tracking per agent/model.

<details>
<summary><b>Tech Stack</b></summary>
<br>

| Layer | Technologies |
|---|---|
| **Gateway** | Rust, Axum, Tonic, Tower (REST, gRPC, SSE, JWT, rate limiting) |
| **Orchestration** | Python, LangGraph, OpenAI, Anthropic, Ollama |
| **Messaging** | NATS JetStream, KV, Pub/Sub |
| **Persistence** | PostgreSQL, ChromaDB |
| **Plugins** | WebAssembly (Wasmtime, WASI) |
| **Observability** | OpenTelemetry (GenAI conventions) |
| **Frontend** | React 19, React Flow, Streamlit |
| **Standard** | MCP Server (spec 2026-07-28) |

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

## Other Projects

### Rust

| Project | Description |
|---|---|
| [rust-web-server](https://github.com/armandojf25/rust-web-server) | REST API with Axum, SQLx, SQLite, tower-http |
| [rust-cli-tools](https://github.com/armandojf25/rust-cli-tools) | CLI tools in Rust: file hasher, JSON formatter, port scanner |
| [rust-field-encryption](https://github.com/armandojf25/rust-field-encryption) | AES-256-GCM field-level encryption for database columns |
| [rust-lambda-template](https://github.com/armandojf25/rust-lambda-template) | Axum on AWS Lambda with dual-mode runtime |
| [axum-hmac-auth](https://github.com/armandojf25/axum-hmac-auth) | HMAC middleware for Axum that verifies request signatures |

### Python & AI

| Project | Description |
|---|---|
| [ai-agent-framework](https://github.com/armandojf25/ai-agent-framework) | Minimal AI agent framework with ReAct pattern, tool use, memory |
| [openai-experiments](https://github.com/armandojf25/openai-experiments) | OpenAI API experiments: chatbot, summarizer, token counter |
| [telegram-bot-python](https://github.com/armandojf25/telegram-bot-python) | Telegram assistant bot with weather, reminders |
| [python-automation](https://github.com/armandojf25/python-automation) | Automation scripts: email sender, PDF generator, Excel processor |
| [python-scripts](https://github.com/armandojf25/python-scripts) | Utility scripts: web scraper, file renamer, API consumer, password generator |
| [nats-fastapi-bridge](https://github.com/armandojf25/nats-fastapi-bridge) | Request/reply over NATS JetStream for FastAPI |
| [nats-courier](https://github.com/armandojf25/nats-courier) | Forward NATS JetStream messages to HTTP services and reply |
| [docker-ml-stack](https://github.com/armandojf25/docker-ml-stack) | Docker Compose template for ML inference behind NATS JetStream |

### TypeScript & React

| Project | Description |
|---|---|
| [portfolio-v3](https://armandofreitas.dev) | Current portfolio (private repo), Next.js, Framer Motion, Tailwind CSS |
| [microservices-nats](https://github.com/armandojf25/microservices-nats) | Event-driven microservices with NATS JetStream, Fastify |
| [nextjs-blog](https://github.com/armandojf25/nextjs-blog) | Blog with Next.js App Router, MDX, Tailwind CSS |
| [typescript-node-api](https://github.com/armandojf25/typescript-node-api) | REST API with TypeScript, Express, TypeORM, PostgreSQL, JWT |
| [react-weather-app](https://github.com/armandojf25/react-weather-app) | Weather dashboard with React, OpenWeatherMap API, dark mode |
| [react-hooks-dashboard](https://github.com/armandojf25/react-hooks-dashboard) | Admin dashboard with React, custom hooks, Chart.js, dark mode |
| [nextjs-landing](https://github.com/armandojf25/nextjs-landing) | Landing page with Next.js, Tailwind CSS, SSG, SEO optimized |
| [task-manager-api](https://github.com/armandojf25/task-manager-api) | Task management REST API with Node.js, Express, MongoDB, JWT |
| [lullovi-landing](https://github.com/armandojf25/lullovi-landing) | Coming soon landing page for Lullovi brand |

### PHP

| Project | Description |
|---|---|
| [symfony-api-platform](https://github.com/armandojf25/symfony-api-platform) | REST/GraphQL API with Symfony and API Platform |
| [symfony4-ecommerce](https://github.com/armandojf25/symfony4-ecommerce) | E-commerce platform with Symfony, Doctrine, Twig and Stripe |
| [symfony-task-manager](https://github.com/armandojf25/symfony-task-manager) | Task manager app with Symfony, Doctrine ORM, FOSUserBundle |
| [laravel-api-rest](https://github.com/armandojf25/laravel-api-rest) | RESTful API with Laravel, Passport OAuth2, API Resources |
| [php-blog-cms](https://github.com/armandojf25/php-blog-cms) | Blog CMS built with PHP, MVC pattern, PDO/MySQL |
| [vue-spa-contacts](https://github.com/armandojf25/vue-spa-contacts) | Contact manager SPA with Vue.js, Vuex, Vue Router and PHP API |

### Infrastructure & DevOps

| Project | Description |
|---|---|
| [docker-homelab](https://github.com/armandojf25/docker-homelab) | Self-hosted homelab: Traefik, Nextcloud, Grafana, Prometheus, Portainer |
| [docker-lamp-stack](https://github.com/armandojf25/docker-lamp-stack) | Docker LAMP stack with PHP-FPM, Nginx, MySQL, phpMyAdmin, Mailhog |
| [github-actions-ci](https://github.com/armandojf25/github-actions-ci) | CI/CD workflows for Node, PHP, Python, Docker build and VPS deploy |
| [dotfiles](https://github.com/armandojf25/dotfiles) | My dotfiles: zsh, neovim (Lua), tmux, git config |

### Mobile & Other

| Project | Description |
|---|---|
| [ios-habit-tracker](https://github.com/armandojf25/ios-habit-tracker) | Habit tracking app built with SwiftUI, MVVM, iOS 17 |
| [godot-platformer](https://github.com/armandojf25/godot-platformer) | 2D platformer with Godot 4.2, pixel art, enemy AI, collectibles |
| [jquery-games](https://github.com/armandojf25/jquery-games) | Mini browser games (Snake, Memory, Quiz) built with jQuery and Canvas |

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
