<div align="left">

# Fazlul Karim Choudhury

**AI Systems & Full-Stack Engineer** · Ex-ADP · India  
*Building deterministic harnesses, context engines, and evaluation infrastructure around LLMs.*

[![Portfolio](https://img.shields.io/badge/Portfolio-fazlul.vercel.app-111827?style=flat-square)](https://fazlul.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-fazlul0127-111827?style=flat-square)](https://linkedin.com/in/fazlul0127)
[![LeetCode](https://img.shields.io/badge/LeetCode-fazlul__karim-111827?style=flat-square)](https://leetcode.com/u/fazlul_karim)

</div>

---

### Projects

#### [`ctx-gate`](https://github.com/FazlulKarimC/ctx-gate) — Context & Boundary Engine for Coding Agents
Zero-daemon local SDK, CLI, and stdio MCP server for TS/JS repos built on Node 24 `node:sqlite` FTS5, TypeScript AST, SHA-256 freshness checks, and exact full-envelope token budgeting.
- **Measured:** `45%` span recall vs `0%` raw `ripgrep` · `40 ms` p95 over persistent MCP (1k files) · `-24%` wire tokens in compact mode · `4/6` vs `3/6` solves & `-38.5%` solve time on shared Gemini A/B tasks.

#### [`LlmForge`](https://github.com/FazlulKarimC/LLM_Forge) · [Live ↗](https://llmforge.vercel.app) — Prompt Governance & Local SDK Evals
Full-stack prompt versioning, decoupled local Python SDK evaluations, and diagnostic reasoning benchmarks (Naive / CoT / ReAct) coordinated on a single Neon PostgreSQL database—no Redis or worker queues.
- **Architecture:** Immutable SHA-256 prompts with ETag SDK caching · 24h idempotent local eval uploads (`<= 64 KB` gates or per-case diffs) · session-level multi-tenancy · McNemar & Cohen's *h* regression checks.

#### [`Agent Harness Lab`](https://github.com/FazlulKarimC/Agent-Harness-Lab) — Deterministic Safety & Reliability Benchmark
Controlled `smolagents` harness (`V0` → `V2`) isolating how validation, retries, policies, and sandboxing affect agent safety, latency, and token cost.
- **Measured:** Composable `PolicyEngine` + `ToolGateway` dropped live social-engineering refund violations to `0` · 24-run ablations separated wrapping vs enforcement · `--network none` Docker sandbox (`364 ms` median) · `222` offline tests + OTel traces.

---

### Open Source Contributions

| Project | PR | What I Fixed |
| :--- | :---: | :--- |
| **Langfuse** | [`#18752`](https://github.com/langfuse/langfuse/pull/18752) | Fixed stale prompt cache race condition where slow DB reads overwrote new cache epochs after invalidation; captured namespace key pre-read + deterministic regression test. |
| **Langfuse** | [`#19300`](https://github.com/langfuse/langfuse/pull/19300) | Added expiry-aware signed media URL renewal with shared in-flight refetching when reopening media chips (co-authored from [`#19219`](https://github.com/langfuse/langfuse/pull/19219)); tested with TanStack `QueryClient` + controlled clock. |
| **Giskard** | [`#2962`](https://github.com/Giskard-AI/giskard-oss/pull/2962) | Fixed Gemini tool-calling bugs: preserved `function_call` alongside empty text and merged parallel `ToolMessage` turns to eliminate `400 INVALID_ARGUMENT` (`+7` tests, `0` pyright errors). |

---

### Experience

**Automatic Data Processing (ADP)** — *Member Technical*
- Secured onboarding APIs for **5,000+ employees** behind AWS API Gateway (`Spring Boot`, `Spring Security` JWT `OncePerRequestFilter`, endpoint RBAC + service-layer ownership checks).
- Built guarded state-machine onboarding & document workflows (`@Transactional` multi-table writes, S3 storage) and role-based React dashboards with centralized Axios JWT interceptors.

---

### Engineering Notes *(from building & benchmarking)*

- **Measure before keeping features:** A 240-run ablation in `ctx-gate` showed 1-hop graph neighbors displaced real bug-fix lines under a 2k-token cap, so they are opt-in.
- **Put guarantees in the harness, not the prompt:** Models cave under persuasion; enforcing policies at the tool gateway dropped executed violations to zero.

---

### Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` · `Python` · `JavaScript` · `Java` · `Go` · `Rust` · `SQL` |
| **AI & Evals** | `MCP` · `RAG` · `OpenTelemetry` · `Agentic Workflows` · `LLM Evaluations` · `LLM-as-a-Judge` . `AI Observability & Tracing`|
| **Backend & Data** | `FastAPI` · `Spring Boot` · `Node.js` · `PostgreSQL` · `SQLite FTS5` · `Prisma` · `SQLAlchemy` · `Redis` |
| **Frontend & Infra** | `Next.js` · `React` · `TanStack Query` · `Docker` · `GitHub Actions` · `AWS` |

---

<sub>**Earlier builds:** <a href="https://quickpaay.vercel.app">QuickPaay</a> (idempotent payments) · <a href="https://brutalkart.app">BrutalKart</a> (e-commerce, 99/99 Lighthouse) · <a href="https://papersight.vercel.app">PaperSight AI</a> (PDF intelligence)</sub>
