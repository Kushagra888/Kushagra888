<div align="center">

# Hi, I'm Kushagra Chavel

### Technical Co-Founder @ [Spineforge](https://www.spineforge.ai/) · AI Systems & Infrastructure Engineer

Building production LLM/MCP infrastructure, zero-egress security guardrails, and full-stack developer systems.  
B.Tech CS '26 · Indore, India *(Open to Remote)*

[![Spineforge](https://img.shields.io/badge/Spineforge-spineforge.ai-2563EB?style=flat-square)](https://www.spineforge.ai/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kushagra--chavel-0A66C2?style=flat-square)](https://www.linkedin.com/in/kushagra-chavel/)
[![LeetCode](https://img.shields.io/badge/LeetCode-1810%20%28Top%207.1%25%29-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/Kush888/)
[![Email](https://img.shields.io/badge/Email-kushagrachavel%40gmail.com-1F2937?style=flat-square&logo=gmail&logoColor=EA4335)](mailto:kushagrachavel@gmail.com)

</div>

---

### What I'm Building Now

**[Spineforge](https://www.spineforge.ai/)** — *Technical Co-Founder (Jun 2026 – Present)*  
An audit-ready, zero-egress **BYOC AI Agent Gateway & Control Plane** that gives engineering, security, and finance teams visibility, guardrails, and spend control over every AI agent and MCP tool in two lines of config.

- **Self-Hosted BYOC Control Plane:** Architected in FastAPI, `asyncpg`, PostgreSQL, and Next.js/TypeScript with `Ed25519`-signed policies, a non-root Distroless container image, and a public Kubernetes Helm chart.
- **`<1ms` Inline VPC Guardrails:** Built entropy secret scanning, checksum PII redaction (Luhn / Verhoeff / India DPDP), reversible RAM masking, and prompt-injection defense — plus an optional Presidio/spaCy VPC ML sidecar.
- **Resilient Routing & MCP Proxy:** Multi-provider LLM failover across OpenAI, Anthropic, Gemini, and Groq with passive circuit breakers, TTFT timeouts, an infinite loop breaker, and a JSON-RPC MCP proxy enforcing per-tool scopes and VPC credential injection.
- **Compliance & Telemetry Outbox:** Durable PostgreSQL outbox exporting schema-pinned (`event.v1`) audit events via OTLP/HTTP and HMAC-SHA256 webhooks with `SHA-256` evidence manifests, verified by `325+` automated `pytest` tests.

---

### Experience & Founder Roles

#### **Technical Co-Founder** · [Spineforge](https://www.spineforge.ai/) *(Jun 2026 – Present · Indore, India)*
- Leading architecture and core infrastructure for the self-hosted BYOC AI Agent Gateway, inline security engine, multi-provider routing/failover, MCP tool governance, and enterprise compliance reporting.

#### **Technical Co-Founder** · [PIRA](https://github.com/Kushagra888/PIRA) *(MSME FinTech · Mar 2026 – May 2026 · Indore, India)*
- Architected a React Native FinTech prototype unifying a UPI/NEFT prepaid escrow wallet and NBFC credit line, paired with a deterministic GST-ITC rule engine resolving vendor GSTINs and computing Section 17(5) tax exclusions.
- Designed RBAC employee sub-wallet controls with per-category spend limits, multi-level approval workflows, and automated Tally/Zoho reconciliation pipelines; authored full SRS and system architecture specifications.

#### **Software Development Engineer (SDE) Intern** · Solytics Partners *(Sep 2025 – Mar 2026 · Remote)*
- Developed core React frontend modules for an enterprise banking **Model Risk Management (MRM)** governance platform supporting model validation, risk monitoring, and regulatory compliance workflows.
- Shipped `5+` React features (improving engagement by `~20%`) and optimized frontend performance, cutting load time by `~30%` and bundle size by `~25%`.
- Resolved `15+` cross-browser and accessibility defects across enterprise dashboards, reducing UI bug reports by `15%`.

---

### Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=3776AB) ![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=flat-square&logo=typescript&logoColor=3178C6) ![Java](https://img.shields.io/badge/Java-111827?style=flat-square&logo=openjdk&logoColor=F89820) ![JavaScript](https://img.shields.io/badge/JavaScript-111827?style=flat-square&logo=javascript&logoColor=F7DF1E) ![SQL](https://img.shields.io/badge/SQL-111827?style=flat-square&logo=postgresql&logoColor=60A5FA) |
| **AI, LLM & Governance** | `LLM Gateways` · `MCP (JSON-RPC)` · `Inline Guardrails` · `Prompt & Code Evaluation` · `LangChain` · `Presidio / spaCy` |
| **Backend & Full-Stack** | ![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=flat-square&logo=fastapi&logoColor=009688) ![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-111827?style=flat-square&logo=react&logoColor=61DAFB) ![React Native](https://img.shields.io/badge/React%20Native-111827?style=flat-square&logo=expo&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-111827?style=flat-square&logo=nodedotjs&logoColor=5FA04E) ![Express](https://img.shields.io/badge/Express-111827?style=flat-square&logo=express&logoColor=white) ![Redux](https://img.shields.io/badge/Redux-111827?style=flat-square&logo=redux&logoColor=764ABC) ![AsyncIO](https://img.shields.io/badge/AsyncIO%20%28asyncpg%29-111827?style=flat-square&logo=python&logoColor=60A5FA) |
| **Infra, Data & Observability** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111827?style=flat-square&logo=postgresql&logoColor=4169E1) ![Supabase](https://img.shields.io/badge/Supabase-111827?style=flat-square&logo=supabase&logoColor=3ECF8E) ![MongoDB](https://img.shields.io/badge/MongoDB-111827?style=flat-square&logo=mongodb&logoColor=47A248) ![Docker](https://img.shields.io/badge/Docker-111827?style=flat-square&logo=docker&logoColor=2496ED) ![Kubernetes](https://img.shields.io/badge/Kubernetes-111827?style=flat-square&logo=kubernetes&logoColor=326CE5) ![Helm](https://img.shields.io/badge/Helm-111827?style=flat-square&logo=helm&logoColor=60A5FA) ![OpenTelemetry](https://img.shields.io/badge/OTLP-111827?style=flat-square&logo=opentelemetry&logoColor=F5A800) |
| **Security & Auth** | `Ed25519` · `HMAC-SHA256` · `SHA-256` · `OAuth 2.0` · `JWT` · `RBAC` · `Zero-Egress BYOC` |

---

### Selected Projects

| Project | Highlights | Stack |
| :--- | :--- | :--- |
| **[Spineforge](https://www.spineforge.ai/)** | Zero-egress BYOC AI Agent Gateway, `<1ms` PII/secret guardrails, multi-provider failover, MCP proxy & signed compliance exports | FastAPI, asyncpg, PostgreSQL, Next.js/TS, Docker, Helm, OTLP |
| **[PIRA](https://github.com/Kushagra888/PIRA)** | Dual-wallet MSME FinTech app combining UPI/NEFT prepaid escrow + NBFC credit line, GST-ITC rule engine & RBAC sub-wallets | React Native, Expo, Zustand, Node.js |
| **[Http-s-Proxy-Interceptor](https://github.com/Kushagra888/Http-s-Proxy-Interceptor)** | Multi-threaded HTTP(S) proxy handling `1,000+` requests at `<100ms` latency & `50+` concurrent connections with live GUI packet inspection | Python (`socket`, `ssl`, `threading`), Tkinter |
| **[SafeDrop](https://github.com/Kushagra888/SafeDrop)** | Secure file-sharing platform with JWT auth (7-day sessions), 50MB uploads, password protection, link expiry & analytics dashboard | MongoDB, Express, React, Node.js, Vite, Redux Toolkit, JWT |
| **[Chatify](https://github.com/Kushagra888/Chatify)** | Real-time messaging application with WebSocket rooms and user authentication | MERN Stack, Socket.io, Redux |

---

### Competitive Programming, Open Source & Education

- **Competitive Programming:** LeetCode Max Rating **1810 (Top 7.1%)** with **1,000+** DSA & algorithmic problems solved in Java and Python ([Kush888](https://leetcode.com/u/Kush888/)).
  - Global Contest Ranks: Biweekly `480 (#159)`, `841 (#163)`, `1133 (#160)` · Weekly `2704 (#456)`.
- **Open Source (GSSoC / SSoC):** `6+` merged PRs building responsive React/JS interfaces and APIs across public repositories (FoodFusion, WebDev100, and more).
- **Leadership & Hackathons:** Team Leader, Smart India Hackathon (**Top 8 / 50+ teams**, ML) · Competitive Programming Member, GDSC.
- **Education:** B.Tech in Computer Science (`2022 – 2026`), Indore Institute of Science and Technology — **CGPA: 8.02/10**.
