# Pol Figuerola (`@sontoriyama`)

**Full-Stack & AI Systems Engineer** · Barcelona, Spain (EU / US Remote)  
*Browser Runtimes · Real-Time Audio Streaming · AI Agent Tooling (MCP)*

Solo builder of [Vozflow](https://vozflow.dev) and upstream contributor to Meta, Microsoft, and AI developer tooling in TypeScript, Python, Rust, and Go.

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
| **[`meta/astryx`](https://github.com/meta/astryx)** | TypeScript · React | Synced external `contentEditable` DOM mutations arriving without `input` events in `ChatComposerInput` via an enabled-only `observeContent` subscription, `draftKey` deduplication for Chromium ordering, and regression tests. | [Merged `#15141`](https://github.com/meta/astryx/pull/15141) *(Fixes `#15129`)* |
| **[`microsoft/intelligent-terminal`](https://github.com/microsoft/intelligent-terminal)** | Rust · Windows | Eliminated JSON quoting/escaping corruption in `wt-agent-hooks` (`PreToolUse`) across Windows `cmd`/PowerShell dispatch via quote-free serialization and regression tests. | [Merged `#1407`](https://github.com/microsoft/intelligent-terminal/pull/1407) *(Fixes `#1406`)* |
| **[`pydantic/pydantic-ai`](https://github.com/pydantic/pydantic-ai)** | Python · AI SDK | Probed OpenAI Chat Completions behavior and authored pre-flight `ModelRequestRejectedError` guards (with matrix tests and cassettes) for tools + reasoning on GPT-5.4 / GPT-5.6. | [Merged `#14887`](https://github.com/pydantic/pydantic-ai/pull/14887) *(via [`#14369`](https://github.com/pydantic/pydantic-ai/pull/14369))* |
| **[`stablyai/orca`](https://github.com/stablyai/orca)** | TypeScript | Fixed Antigravity session-resume launch recipes to replay only the resolved `--model` flag on follow-ups, preventing empty-model runtime failures. | [Merged `#43217`](https://github.com/stablyai/orca/pull/43217) *(Fixes `#43154`)* |
| **[`Gentleman-Programming/gentle-ai`](https://github.com/Gentleman-Programming/gentle-ai)** | Go | Exposed managed delegation subagents in the OpenCode V2 catalog while keeping internal review roles hidden and preserving user model overrides and legacy install detection. | [Merged `#6133`](https://github.com/Gentleman-Programming/gentle-ai/pull/6133) *(Closes `#5703`)* |
| **[`egdev6/quorb`](https://github.com/egdev6/quorb)** | Rust · Windows | Implemented a Windows 10 compatibility fallback using geometric clipping. | [Merged `#321`](https://github.com/egdev6/quorb/pull/321) |
| **[`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code)** | Docs · MCP | Authored MCP Quick Start guides, configuration specifications, and runnable setup examples for the Qwen-Agent CLI. | [Merged `#796`](https://github.com/QwenLM/qwen-code/pull/796) |

---

### Open-Source AI Agent Tooling

#### [`@sontoriyama/mcp-code-mode`](https://github.com/sontoriyama/mcp-code-mode) *([npm `v1.2.1`](https://www.npmjs.com/package/@sontoriyama/mcp-code-mode) · Node.js ≥ 20 & Bun · `~201 kB` packed · 0 core deps · OIDC provenance · MIT)*
Local Code Mode bridge and dual-era MCP server (`--serve-mcp` over stdio and `--http` Streamable HTTP) that collapses upstream MCP tool catalogs into 3 static tools (`run_code`, `read_spill`, `list_tools`) and batches `N` MCP (stdio + Streamable HTTP/SSE) or CLI calls into **1 turn** with bounded stdout, lossless disk spill, and an optional QuickJS-WASM sandbox.

* **Measured benchmark (`npm run bench`, zero network):** Collapses a realistic 42-tool GitHub+Filesystem MCP catalog from **~5,618** to **~682 schema tokens** (`-88%` with `--catalog-limit 0`, 0 upstream spawns on `tools/list`; `-63%` at default `6000`-char budget; `-90%` on 120 tools), cuts 10× ~4 KB MCP payloads from **10 turns / ~10,321 tok** to **1 turn / ~175 tok** (`-98.3%`), and runs 6× concurrent 40 ms ops in **1 turn**.
* **Zero-dep MCP bridge, server & library:** Supports **stdio** and **Streamable HTTP/SSE** upstreams, dual-era `--serve-mcp` (`2026-07-28` + legacy) over stdio or `--http`, embeddable `mcp-code-mode/lib` (`runProgram`) with SemVer `1.0.0` contract, standalone Bun binary builds, read-only `--cache`, lazy `Proxy` spawn, bidirectional JSON-RPC `ping`, `AbortSignal` + `notifications/cancelled`, POSIX/Windows process-tree cleanup, and `--allow-tools` filtering.
* **Optional QuickJS-WASM sandbox (`--sandbox quickjs`):** Opt-in capability-based isolation via optional peer dependencies (`quickjs-emscripten-core` + `@jitl/quickjs-ng-wasmfile-release-sync`, keeping core at **0 dependencies**), fail-closed startup, no guest filesystem/network/env access, memory/stack/CPU/bridge byte limits, and host-enforced `--allow-tools` checks across a narrow JSON bridge.
* **Execution, setup & onboarding:** Atomic `--setup` across **20 agent targets** (Claude Code, Claude Desktop, Codex, Cursor, Gemini, Pi, VS Code, Copilot, Windsurf, Roo Code, Cline, Kilo Code, Zed, Kiro, Jan, LM Studio, AnythingLLM Desktop, Chatbox, plus `--direct-node` for Windows hosts without a shell), inline `-e` / `stdin` / `--body-file` / ESM execution with `mapBounded`, `0600` disk spill + `spill.read()` / `spill.grep()`, `--install-skill` / `--doctor` diagnostics, declarative CLI manifests, and CI green across Ubuntu, macOS, and Windows × Node 20/22/24 + Bun.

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
