<!--
  nt2311-vn/nt2311-vn — Profile README
  Rendered on https://github.com/nt2311-vn
-->

<h1 align="center">
  <a href="https://github.com/nt2311-vn">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3500&pause=800&color=00ADD8&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Toan+%F0%9F%91%8B;Software+Engineer+%C2%B7+AI+Agent+Platforms;Go+%C2%B7+Rust+%C2%B7+Zig+%C2%B7+TypeScript;Building+sandboxes%2C+durable+workers+and+LLM+systems" alt="Typing intro" />
  </a>
</h1>

<p align="center">
  <a href="https://github.com/nt2311-vn?tab=followers"><img src="https://img.shields.io/github/followers/nt2311-vn?style=for-the-badge&logo=github&label=Followers&color=00ADD8" /></a>
  <a href="https://github.com/nt2311-vn?tab=repositories&sort=stargazers"><img src="https://img.shields.io/github/stars/nt2311-vn?style=for-the-badge&logo=github&label=Stars&color=F74C00" /></a>
  <img src="https://komarev.com/ghpvc/?username=nt2311-vn&style=for-the-badge&color=blueviolet&label=Profile+Views" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/toan-nguyen-683709113/">LinkedIn</a>
  ·
  <a href="https://github.com/nt2311-vn">GitHub</a>
</p>

---

### 🧭 About

I am a **Software Engineer** focused on AI-agent platforms, systems software,
backend services, and enterprise automation. I design modular systems with
explicit domain ownership, typed contracts, durable workers, secure execution
boundaries, and operational recovery. My strongest working languages are **Go**,
**Rust**, **Zig**, and **TypeScript**.

- 🧠  Building AI-agent orchestration, RAG, LLM gateways, WASI/microVM sandboxes, and durable workflow systems.
- 🏗️  Applying Domain-Driven Design, modular architecture, BFF composition, event-driven integration, and failure-aware workers.
- ☁️  Working across AWS, Anthropic Claude, OpenAI APIs, Linux, and the Linux Foundation open-source ecosystem.
- 🌏  Based in 🇻🇳 Vietnam · open to collaboration on Go / Rust / Zig infrastructure and AI-platform engineering.

---

### 🚀 Featured Projects

| Project | Stack | What it does |
| --- | --- | --- |
| **[clawbox](https://github.com/nt2311-vn/clawbox)** | Rust · Leptos · Axum · PostgreSQL · Redis | AI-agent execution control plane with sandboxed jobs, durable Postgres-backed workers, DAG workflows, cron scheduling, cancellation, artifacts, and live WebSocket logs. |
| **[neosandbox](https://github.com/nt2311-vn/neosandbox)** | Zig · Rust · KVM · WASI · vsock | Tiered agent sandbox runtime: fast WASI execution for constrained workloads and Linux microVM isolation for stronger boundaries, with a Rust control plane and Zig kernel-facing paths. |
| **RAMQ** | Zig · daemon · resource ledger | Non-interactive command wrapper and daemon for agent workflows. Preserves literal argv, stdout/stderr, exit status, ownership, bounded retry, resource accounting, and explicit uncertainty handling. |
| **Sentinel platform** | Rust · Axum · SQLx · Leptos · Tauri | Modular security platform organized around Device, Threat, and Incident bounded contexts, context-owned persistence, authenticated BFF composition, outbox/inbox recovery, and tenant-aware application contracts. |
| **ERP / NetSuite automation** | SuiteScript 2.1 · JavaScript · SDF · Kafka | Domain-oriented ERP automation for orders, inventory, costing, billing, VAT, fulfillment, statements, and integrations, with thin entry points, typed JSDoc contracts, idempotent workers, and sandbox-gated deployment. |
| **[onnx-inference](https://github.com/nt2311-vn/onnx-inference)** | Rust · ONNX Runtime | Production HTTP service for embeddings, classification and NER with batched ONNX inference. |
| **[llm-gateway](https://github.com/nt2311-vn/llm-gateway)** | Go · chi · zap | Lightweight LLM gateway with rate-limiting, structured logging and provider routing. |
| **[go-langchain-rag](https://github.com/nt2311-vn/go-langchain-rag)** | Go · langchaingo · Qdrant | End-to-end RAG: PDF ingestion, embeddings, vector search and chat over your docs. |

### 🧱 Architecture focus

- **AI-agent platforms:** orchestration, tool execution, provider routing, RAG,
  artifacts, live logs, cancellation, and durable job state.
- **Secure execution:** WASI and microVM tiers, Linux namespaces, KVM/vsock
  control paths, resource limits, auditability, and explicit trust boundaries.
- **Modular backend design:** Domain-Driven Design, bounded contexts, domain
  ownership, application ports, context-owned persistence, and typed contracts.
- **Web and BFF systems:** Go HTTP services, Rust/Axum APIs, Leptos SSR and
  hydration, authenticated BFF composition, and clients that do not bypass the
  platform authorization boundary.
- **ERP and integration engineering:** event-driven payload lifecycles,
  Map/Reduce and scheduled workers, idempotency, retries, reconciliation,
  inventory/costing correctness, and narrow SDF deployment scopes.

---

### 🧩 Tech Stack

#### Languages
<p>
  <img src="https://img.shields.io/badge/Go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Zig-%23F7A41D.svg?style=for-the-badge&logo=zig&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" />
</p>

#### Backend / Systems
<p>
  <img src="https://img.shields.io/badge/Tokio-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Axum-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Leptos-%23EF3939.svg?style=for-the-badge&logo=leptos&logoColor=white" />
  <img src="https://img.shields.io/badge/Ratatui-%23F7DF1E.svg?style=for-the-badge&logo=rust&logoColor=black" />
  <img src="https://img.shields.io/badge/Crossterm-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Rustix-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/sqlx-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/NVML-%2376B900.svg?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/%2Fproc%20%26%20%2Fsys-%23000000.svg?style=for-the-badge&logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/Gin-%2300ACD7.svg?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/GORM-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/sqlc-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-%23000000.svg?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" />
  <img src="https://img.shields.io/badge/TailwindCSS-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white" />
</p>

#### Data & Infra
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-%23003B57.svg?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-%23DC382D.svg?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Qdrant-%23DC382D.svg?style=for-the-badge&logo=qdrant&logoColor=white" />
  <img src="https://img.shields.io/badge/Keycloak-%234D4D4D.svg?style=for-the-badge&logo=keycloak&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-%232496ED.svg?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Podman-%23892CA0.svg?style=for-the-badge&logo=podman&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-%23326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Helm-%230F1689.svg?style=for-the-badge&logo=helm&logoColor=white" />
  <img src="https://img.shields.io/badge/ArgoCD-%23EF7B4D.svg?style=for-the-badge&logo=argo&logoColor=white" />
  <img src="https://img.shields.io/badge/SonarQube-%234E9BCD.svg?style=for-the-badge&logo=sonarqube&logoColor=white" />
  <img src="https://img.shields.io/badge/gRPC-%23244c5a.svg?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Protobuf-%23A4373A.svg?style=for-the-badge&logo=protobuf&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux%20Foundation-%23003B5C.svg?style=for-the-badge&logo=linuxfoundation&logoColor=white" />
  <img src="https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>

#### AI / ML
<p>
  <img src="https://img.shields.io/badge/Ollama-%23000000.svg?style=for-the-badge&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-%231C3C3C.svg?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-%23005CED.svg?style=for-the-badge&logo=onnx&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-%230194E2.svg?style=for-the-badge&logo=mlflow&logoColor=white" />
  <img src="https://img.shields.io/badge/HuggingFace-%23FFD21E.svg?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Claude-%23D97757.svg?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Anthropic-%23D97757.svg?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI-%23412991.svg?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCode-%23000000.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white" />
  <img src="https://img.shields.io/badge/Windsurf-%2300B4D8.svg?style=for-the-badge&logo=windsurf&logoColor=white" />
  <img src="https://img.shields.io/badge/Cursor-%23000000.svg?style=for-the-badge&logo=cursor&logoColor=white" />
</p>

#### Editors & Workflow
<p>
  <img src="https://img.shields.io/badge/NeoVim-%2357A143.svg?&style=for-the-badge&logo=neovim&logoColor=white" />
  <img src="https://img.shields.io/badge/VS%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white" />
  <img src="https://img.shields.io/badge/mise-%23BC4F1B.svg?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/just-%23004088.svg?style=for-the-badge&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Catppuccin-F5C2E7?style=for-the-badge&labelColor=1E1E2E&color=F5C2E7" />
  <img src="https://img.shields.io/badge/Git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Firefox-FF7139?style=for-the-badge&logo=Firefox-Browser&logoColor=white" />
  <img src="https://img.shields.io/badge/Chrome-4285F4?style=for-the-badge&logo=GoogleChrome&logoColor=white" />
</p>

---

### 📈 GitHub Stats

<p align="center">
  <a href="https://github.com/nt2311-vn">
    <img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=nt2311-vn&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=tokyonight" />
    <img height="165" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nt2311-vn&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" />
  </a>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=nt2311-vn&hide_border=true&theme=tokyonight" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=nt2311-vn&theme=tokyonight&no-frame=true&row=1&column=7&margin-w=8" alt="GitHub trophies" />
</p>

---

### 🐍 Contribution Snake — theme-aware

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nt2311-vn/nt2311-vn/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nt2311-vn/nt2311-vn/output/github-contribution-grid-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/nt2311-vn/nt2311-vn/output/github-contribution-grid-snake.svg" />
</picture>

<!--
  GitHub Action to keep the snake fresh (`.github/workflows/snake.yml`):

  name: generate snake
  on:
    schedule: [{ cron: "0 */12 * * *" }]
    workflow_dispatch:
    push: { branches: [main] }
  permissions: { contents: write }
  jobs:
    generate:
      runs-on: ubuntu-latest
      steps:
        - uses: Platane/snk/svg-only@v3
          with:
            github_user_name: nt2311-vn
            outputs: |
              dist/github-contribution-grid-snake.svg
              dist/github-contribution-grid-snake-dark.svg?palette=github-dark
        - uses: crazy-max/ghaction-github-pages@v4
          with:
            target_branch: output
            build_dir: dist
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
-->

---

<p align="center"><i>“Make it work, make it right, make it fast — then sandbox it.”</i></p>
