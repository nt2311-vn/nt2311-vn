# Toan Nguyen

<p align="center">
  <img src="./assets/profile-banner.svg" alt="Toan Nguyen — Software Engineer building AI agent platforms, healthcare systems, and secure infrastructure" width="100%" />
</p>

<p align="center">
  <code>AI AGENT PLATFORMS</code>
  ·
  <code>HEALTHCARE SYSTEMS</code>
  ·
  <code>SECURE INFRASTRUCTURE</code>
</p>

<p align="center">
  Building secure, resilient software that helps teams and AI agents deliver faster.<br />
  <a href="https://www.linkedin.com/in/toan-nguyen-683709113/">LinkedIn</a>
  ·
  <a href="https://github.com/nt2311-vn">GitHub</a>
  ·
  <a href="https://github.com/nt2311-vn?tab=repositories">Projects</a>
</p>

## About

I am a **Software Engineer** focused on AI-agent platforms, backend and systems
engineering, healthcare software, and enterprise automation. I work primarily
with **Go, Rust, TypeScript, and Zig**, designing modular systems with explicit
domain ownership, typed contracts, durable workers, secure execution boundaries,
and practical operational recovery.

My work sits at the intersection of product engineering and platform design:

- Build full-stack healthcare platforms serving millions of users in Vietnam
  across B2C, B2B, and corporate segments.
- Design multi-agent platforms, agent development kits (ADKs), retrieval,
  routing, instruction skills, harnesses, evaluations, and durable workflows.
- Create isolated, ephemeral sandboxes for agents and untrusted code, with clear
  resource, security, and recovery boundaries.
- Audit large enterprise systems for integration, cybersecurity, integrity, and
  risk issues, then turn findings into actionable architecture improvements.
- Build and support full-stack ERP platforms across departments including
  operations, orders, inventory, finance, billing, reporting, and integrations.

## AI as engineering leverage

I use AI to accelerate the complete software delivery loop—not just code
generation. Each stage remains reviewable and bounded by engineering controls:

1. **Understand** — explore requirements, summarize domain knowledge, and
   retrieve relevant context. *Control:* source traceability, explicit
   assumptions, and human review.
2. **Design** — compare architectures, identify boundaries, and draft contracts
   and workflows. *Control:* domain ownership, threat modeling, and decision
   records.
3. **Build** — generate implementation scaffolding, adapters, tests, and
   documentation. *Control:* typed interfaces, small changes, and code review.
4. **Verify** — create test cases, analyze failures, and evaluate agent
   behavior. *Control:* automated tests, evaluation gates, and reproducible
   harnesses.
5. **Operate** — investigate incidents, explain telemetry, and improve
   repetitive runbooks. *Control:* observability, least privilege, and recovery
   paths.

The goal is reliable leverage: shorter feedback loops, better coverage, and
faster delivery without weakening security, accountability, or engineering
judgment.

## What I build

| Area | Focus |
| --- | --- |
| **AI-agent platforms** | Orchestration, tool execution, provider routing, RAG, memory, evaluations, artifacts, live logs, cancellation, and durable job state. |
| **Healthcare platforms** | Reliable workflows for test ordering, record tracking, health tracking, and digital transformation across consumer, business, and corporate services. |
| **Distributed systems** | Go and Rust services, TypeScript applications, BFF/API composition, event-driven integration, durable workers, retries, reconciliation, and failure recovery. |
| **Secure execution** | WASI and microVM isolation, ephemeral environments, resource limits, auditability, and explicit trust boundaries for agent workloads. |
| **Secure communications** | Messaging designs where a server compromise alone is insufficient to recover client content, supported by careful key lifecycle and endpoint security. |
| **Full-stack ERP platforms** | Modular support for multiple departments, business workflows, data movement, controls, reconciliation, reporting, and integrations. |

## Selected work

- **[clawbox](https://github.com/nt2311-vn/clawbox)** · `Rust` · `Leptos` ·
  `Axum` · `PostgreSQL` · `Redis` — Agent execution control plane with
  sandboxed jobs, durable workers, DAG workflows, scheduling, cancellation,
  artifacts, and live logs.
- **[neosandbox](https://github.com/nt2311-vn/neosandbox)** · `Zig` · `Rust` ·
  `KVM` · `WASI` · `vsock` — Tiered sandbox runtime combining fast WASI
  execution with stronger Linux microVM isolation.
- **RAMQ** · `Zig` · Linux daemon — Resource-aware command execution for agent
  workflows with literal argument handling, separate output streams, exit-status
  fidelity, bounded retry, and ownership tracking.
- **Sentinel platform** · `Rust` · `Axum` · `SQLx` · `Leptos` · `Tauri` —
  Modular security platform organized around Device, Threat, and Incident
  domains with tenant-aware contracts, BFF composition, and recovery-aware
  integration.
- **[onnx-inference](https://github.com/nt2311-vn/onnx-inference)** · `Rust` ·
  `ONNX Runtime` — HTTP inference service for embeddings, classification, and
  named-entity recognition.
- **[llm-gateway](https://github.com/nt2311-vn/llm-gateway)** · `Go` · `chi` ·
  `zap` — Lightweight LLM gateway with provider routing, rate limiting, and
  structured logging.
- **[go-langchain-rag](https://github.com/nt2311-vn/go-langchain-rag)** · `Go` ·
  `LangChain` · `Qdrant` — Document ingestion, embeddings, vector search, and
  conversational retrieval.

## Engineering approach

- **Domain-Driven Design:** bounded contexts, explicit ownership, cohesive
  modules, and contracts that reflect real business capabilities.
- **Reliable workflows:** durable state, idempotency, bounded retries,
  reconciliation, cancellation, and recovery designed into the system.
- **Secure boundaries:** least privilege, sandbox isolation, threat modeling,
  auditability, and defense in depth.
- **Practical architecture:** simple interfaces, narrow dependencies, observable
  behavior, and designs that remain understandable as systems grow.

## Working stack

**Languages**  Go · Rust · TypeScript · Zig · Python

**Backend and web**  Axum · Tokio · Go HTTP · Node.js · React · Leptos · BFFs ·
REST · gRPC · Protobuf

**Data and messaging**  PostgreSQL · SQLite · Redis · Qdrant · Kafka · ONNX
Runtime

**Infrastructure**  AWS · Linux · Kubernetes · Docker · Podman · KVM · WASI ·
Linux Foundation ecosystem

**AI platforms**  Anthropic Claude · OpenAI APIs · LangChain · Ollama · RAG ·
agent orchestration · evaluation harnesses

## Connect

I am interested in building dependable AI products, developer platforms,
healthcare systems, and secure distributed infrastructure.

<p>
  <a href="https://www.linkedin.com/in/toan-nguyen-683709113/">Connect on LinkedIn</a>
  ·
  <a href="https://github.com/nt2311-vn?tab=repositories">Explore my repositories</a>
</p>
