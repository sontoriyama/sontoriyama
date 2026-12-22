# Pol Figuerola (`@sontoriyama`)

**Full-Stack & AI Systems Engineer** · Barcelona, Spain (EU / US Remote)  
*Browser Runtimes · Real-Time Audio Streaming · AI Agent Tooling (MCP)*

Solo builder of [Vozflow](https://vozflow.dev) and upstream contributor to AWS Labs, Meta, Microsoft, and AI developer tooling across TypeScript, Python, Rust, and Go.

---

### Flagship Product — [Vozflow](https://vozflow.dev)

Creator and sole engineer behind **[Vozflow](https://vozflow.dev)**, a Chrome Manifest V3 extension and vertically optimized cloud platform for real-time ASR, streaming TTS, and context-aware text refinement inside browser workflows.

* **Browser Audio & MV3 Runtime:** Custom `AudioWorklet` capture, zero-copy `Transferable` `ArrayBuffer` messaging, OPFS off-heap workers, a 24 kHz PCM jitter-buffered `AudioStreamPlayer`, deterministic Offscreen teardown, and closed Shadow DOM UI isolation.
* **Streaming AI Pipeline:** Prosodic text chunking with adaptive NDJSON prefetch for streaming TTS, paired with real-time ASR and size-tiered media routing (inline vs. File API) using `O(1)` RAM multipart disk streaming and strict media validation.
* **Cloud Infra & Billing (Fly.io 6PN):** Bun + Elysia running in `< 1 GB` RAM across a 3-node private 6PN topology (app, PostgreSQL, Valkey) with sticky sessions, distributed rate limiting, two-phase transactional credit escrow, and automated Stripe dispute safeguards.
* **Security & Backups:** Encrypted R2 backups (`ML-KEM-768 + X25519` hybrid post-quantum) covering PostgreSQL, Valkey, Clerk, and Stripe state.

---

### Selected Upstream Open-Source Contributions

| Repository | Stack | Verified Impact | PR |
| :--- | :--- | :--- | :--- |
| **[`awslabs/cli-agent-orchestrator`](https://github.com/awslabs/cli-agent-orchestrator)** | TypeScript · React | Built an accessible in-app folder browser (`FolderBrowserModal`) and Settings integration over `GET /fs/dirs` (`+744 / -7`) with `useGeneration` stale-response guards, `busyRef` submit locking, normalized duplicate checks, error recovery, and 32 Vitest tests (100% patch coverage). | [Merged `#1857`](https://github.com/awslabs/cli-agent-orchestrator/pull/1857) *(Closes `#282`)* |
| **[`meta/astryx`](https://github.com/meta/astryx)** | TypeScript · React | Synced external `contentEditable` DOM mutations arriving without `input` events in `ChatComposerInput` via an enabled-only `observeContent` subscription, `draftKey` deduplication for Chromium ordering, and regression tests. | [Merged `#15141`](https://github.com/meta/astryx/pull/15141) *(Fixes `#15129`)* |
| **[`microsoft/intelligent-terminal`](https://github.com/microsoft/intelligent-terminal)** | Rust · Windows | Eliminated JSON quoting/escaping corruption in `wt-agent-hooks` (`PreToolUse`) across Windows `cmd`/PowerShell dispatch via quote-free serialization and regression tests. | [Merged `#1407`](https://github.com/microsoft/intelligent-terminal/pull/1407) *(Fixes `#1406`)* |
| **[`pydantic/pydantic-ai`](https://github.com/pydantic/pydantic-ai)** | Python · AI SDK | Probed OpenAI Chat Completions behavior and authored pre-flight `ModelRequestRejectedError` guards (with matrix tests and cassettes) for tools + reasoning on GPT-5.4 / GPT-5.6. | [Merged `#14887`](https://github.com/pydantic/pydantic-ai/pull/14887) *(via [`#14369`](https://github.com/pydantic/pydantic-ai/pull/14369))* |
| **[`stablyai/orca`](https://github.com/stablyai/orca)** | TypeScript | Fixed Antigravity session-resume launch recipes to replay only the resolved `--model` flag on follow-ups, preventing empty-model runtime failures. | [Merged `#43217`](https://github.com/stablyai/orca/pull/43217) *(Fixes `#43154`)* |
| **[`Gentleman-Programming/gentle-ai`](https://github.com/Gentleman-Programming/gentle-ai)** | Go | Exposed managed delegation subagents in the OpenCode V2 catalog while keeping internal review roles hidden and preserving user model overrides and legacy install detection. | [Merged `#6133`](https://github.com/Gentleman-Programming/gentle-ai/pull/6133) *(Closes `#5703`)* |
| **[`egdev6/quorb`](https://github.com/egdev6/quorb)** | Rust · Windows | Implemented a Windows 10 compatibility fallback using geometric clipping. | [Merged `#321`](https://github.com/egdev6/quorb/pull/321) |
| **[`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code)** | Docs · MCP | Authored MCP Quick Start guides, configuration specifications, and runnable setup examples for the Qwen-Agent CLI. | [Merged `#796`](https://github.com/QwenLM/qwen-code/pull/796) |

---

### Open-Source AI Agent Tooling

#### [`@sontoriyama/mcp-code-mode`](https://github.com/sontoriyama/mcp-code-mode) *([npm](https://www.npmjs.com/package/@sontoriyama/mcp-code-mode) · Node.js ≥ 20 & Bun · 0 core deps · OIDC provenance · MIT)*
Not just an MCP proxy: a portable JS code-mode runtime and MCP/HTTP gateway (`--serve-mcp`, `--http`) that lets AI agents combine **MCP servers + local CLIs + searchable `spill.grep()` + cross-run caching + production host guardrails** in **1 turn**.

* **Mix MCP + CLIs & measured token savings (`npm run bench`):** Collapses upstream stdio/HTTP/SSE catalogs into 5 static tools (`--catalog-limit 0`, 0 upstream spawns until first use) — **-62%** real Gemini `count_tokens` on a 42-tool GitHub+FS catalog, **-67%** on 120 tools, **-81% / -90%** on a 200-tool typed catalog (`outputSchema` → TS), and **-93.4%** payload tokens across 10× ~4 KB calls (10 turns → 1) — while mixing `execTool`/`execJson`, built-in plugins (`gh`, `engram`), and declarative `--manifest` CLIs in the same script.
* **Searchable disk spill & cross-run caching:** Oversized program outputs spill to `0600` files outside the repo with regex `spill.grep()` / `spill.read()` instead of blind truncation or re-runs; `readOnlyHint` `--cache` (~12× faster warm hits) and a shared `--serve-mcp --http --cache` gateway serve all local agents.
* **Production guardrails by default:** Prose-safe secret redaction (`[redacted]` on real credentials like `Bearer <token>` without false-positiving `"Bearer token is required"`), default `destructiveHint` blocking, `--policy readonly`, `--deny-tools`/`--deny-servers`, pre-dispatch `QUOTA_*` limits, payload-free HMAC NDJSON `--audit-log`, and fail-closed QuickJS-ng WASM isolation (`--sandbox quickjs`).
* **Zero-friction DX & CI:** Atomic `--setup` and `--doctor` across **20+ agent harnesses** (Cursor, Claude Code, Codex, Antigravity, Windsurf, Cline, Jan, LM Studio, Zed, opencode…) with SHA-256 skill-drift checks and automatic Windows `--direct-node`, compact `--help` / `--help-all`, embeddable `mcp-code-mode/lib`, optional standalone binary, and **15 CI jobs** (Ubuntu, macOS, Windows × Node 20/22/24 + Bun + dedicated QuickJS-WASM jobs).

---

### Core Technical Stack

* **Primary Production Stack:** TypeScript, Bun, Node.js, React 19, Chrome Extensions (Manifest V3, Service Workers, Offscreen API, Web Audio / `AudioWorklet`, OPFS), Elysia, WebSockets / NDJSON, PostgreSQL, Redis / Valkey.
* **AI & Infra:** Gemini API, Whisper (ASR), Model Context Protocol (MCP), Fly.io, Docker, Clerk, Stripe.
* **Upstream Contribution Languages:** Python, Rust, Go.

---

### Contact

Open to **Full-Stack**, **AI Systems**, and **Browser/Runtime Engineering** roles (Remote EU/US or Barcelona).

* **Product:** [vozflow.dev](https://vozflow.dev)
* **LinkedIn:** [linkedin.com/in/pol-figuerola](https://www.linkedin.com/in/pol-figuerola)
* **Email:** [sontoriyama@gmail.com](mailto:sontoriyama@gmail.com)
