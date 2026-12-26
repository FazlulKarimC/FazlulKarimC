<div align="left">

# Fazlul Karim Choudhury

**AI Systems & Full-Stack Engineer** · Ex-ADP  
*Building deterministic harnesses, context engines, and evaluation infrastructure around LLMs.*

[![Portfolio](https://img.shields.io/badge/Portfolio-fazlul.vercel.app-111827?style=flat-square)](https://fazlul.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-fazlul0127-111827?style=flat-square)](https://linkedin.com/in/fazlul0127)
[![LeetCode](https://img.shields.io/badge/LeetCode-fazlul__karim-111827?style=flat-square)](https://leetcode.com/u/fazlul_karim)

</div>

---

### Projects

#### [`LlmForge`](https://github.com/FazlulKarimC/LLM_Forge) · [Live ↗](https://llmforge.vercel.app) — Prompt Governance & Local SDK Evals *(Active)*
Full-stack prompt versioning, decoupled local Python SDK evaluations, and diagnostic reasoning benchmarks (Naive / CoT / ReAct) coordinated on a single Neon PostgreSQL database—no Redis or worker queues.
- **Architecture & Proof:** Immutable SHA-256 prompts with ETag SDK caching · 24h idempotent uploads (`10` concurrent duplicates → `1` run, `0` `500`s) · session-level multi-tenancy · McNemar & Cohen's *h* gates · rolling p50/p95 + DB pool telemetry · `627` automated tests & CI OpenAPI-to-TS contract checks.

#### [`ctx-gate`](https://github.com/FazlulKarimC/ctx-gate) — Context & Boundary Engine for Coding Agents
Zero-daemon local SDK, CLI, and stdio MCP server for TS/JS repos built on Node 24 `node:sqlite` FTS5, TypeScript AST, SHA-256 freshness checks, and exact full-envelope token budgeting.
- **Measured:** `45%` span recall vs `0%` raw `ripgrep` · `-46%` warm CLI latency (`2,488 ms` → `1,335 ms`) & `40 ms` p95 over persistent MCP (`1,006` files) · `-24%` wire tokens in compact mode (`0%` recall loss) · `4/6` vs `3/6` solves & `-38.5%` solve time on shared Gemini A/B tasks.

#### [`Agent Harness Lab`](https://github.com/FazlulKarimC/Agent-Harness-Lab) — Deterministic Safety & Reliability Benchmark
Controlled `smolagents` harness (`V0` → `V2`) isolating how validation, retries, policies, and sandboxing affect agent safety, latency, and token cost.
- **Measured:** `PolicyEngine` + `ToolGateway` cut live social-engineering refund violations `2` → `0` on Gemma 4 (`67` live runs, `63` cached for zero-cost replay) · 24-run ablations separated wrapping vs enforcement · non-root, `--network none` Docker sandbox (`364 ms` median) · `222` unit/replay + `20` Docker sandbox tests + OTel traces.

---

### Open Source Contributions

| Project | PR | What I Fixed |
| :--- | :---: | :--- |
| **Langfuse** | [`#18752`](https://github.com/langfuse/langfuse/pull/18752) | Fixed a Redis cache-epoch race condition where slow DB reads overwrote refreshed prompt caches; captured the cache key pre-read with a deterministic Vitest regression test. |
| **Langfuse** | [`#19300`](https://github.com/langfuse/langfuse/pull/19300) | Added lazy, expiry-aware signed media URL renewal with deduplicated in-flight refetches in React/TanStack Query when reopening media chips. |
| **Giskard** | [`#2962`](https://github.com/Giskard-AI/giskard-oss/pull/2962) | Fixed two Gemini tool-calling bugs in `GoogleChatTranslator`: preserved `function_call` alongside empty text and merged consecutive `ToolMessage` turns to prevent `400 INVALID_ARGUMENT` (`5` new + `2` updated tests, `0` `basedpyright` errors). |
| **Darnit** *(OpenSSF)* | [`#1157`](https://github.com/darnitdevorg/darnit/pull/1157) | Threaded the passed TOML framework path through the Python FastMCP server so standalone/edited frameworks aren't lost or shadowed, and blocked untrusted in-repo configs with symlink-safe path checks. |
| **Privateer** *(OpenSSF)* | [`#650`](https://github.com/privateerproj/pvtr/pull/650) | Caught blank/whitespace policy list entries during Go CLI config validation instead of failing at runtime, mirroring `privateer-sdk` error, warning, and override rules (`94.4%` coverage). |
| **gittuf** *(OpenSSF)* | [`#1878`](https://github.com/gittuf/gittuf/pull/1878) | Fixed silent modal error freezes across all 6 Trust › Keys & Thresholds Go TUI forms where hidden error dialogs swallowed keyboard input and caused accidental exits. |

---

### Experience

**Automatic Data Processing (ADP)** — *Member Technical (Software Engineer)* · `Oct 2023 – Sep 2024`
- Secured onboarding APIs for **5,000+ employees** behind AWS API Gateway (`Spring Boot`, `Spring Security` JWT `OncePerRequestFilter`, endpoint RBAC + service-layer ownership checks).
- Built guarded state-machine onboarding & document workflows (`@Transactional` multi-table writes, S3 storage) and role-based React dashboards with centralized Axios JWT interceptors.

---

### Engineering Notes *(from building & benchmarking)*

- **Measure before keeping features:** A 240-run ablation in `ctx-gate` (`1k`/`2k`/`4k` token budgets) showed 1-hop import neighbors displaced real bug-fix lines under tight budgets, so they are opt-in.
- **Put guarantees in the harness, not the prompt:** Models cave under persuasion; enforcing deterministic policies at the tool gateway cut live unauthorized refund executions from `2` to `0` on Gemma 4.

---

### Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` · `Python` · `JavaScript` · `Java` · `Go` · `Rust` · `SQL` |
| **AI & Evals** | `MCP` · `Agentic Workflows` · `LLM Evaluations` · `AI Guardrails` · `RAG` · `Function Calling` · `LLM-as-a-Judge` |
| **Backend & Data** | `FastAPI` · `Spring Boot` · `Node.js` · `PostgreSQL` · `pgvector` · `SQLite FTS5` · `Prisma` · `SQLAlchemy` · `Redis` |
| **Frontend & Infra** | `Next.js` · `React` · `TanStack Query` · `Docker` · `OpenTelemetry` · `GitHub Actions` · `AWS` · `Pytest` · `Vitest` |

---

<sub><b>Earlier builds:</b> <a href="https://quickpaay.vercel.app">QuickPay</a> (payment gateway & double-entry ledger) · <a href="https://brutalkart.vercel.app">Brutalkart</a> (transactional e-commerce) · <a href="https://papersight.vercel.app">PaperSight AI</a> (pgvector RAG & PDF chat)</sub>
