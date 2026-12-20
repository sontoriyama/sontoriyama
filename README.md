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

#### [`@sontoriyama/mcp-code-mode`](https://github.com/sontoriyama/mcp-code-mode) *([npm `v2.0.1`](https://www.npmjs.com/package/@sontoriyama/mcp-code-mode) · Node.js ≥ 20 & Bun · `~280 kB` packed · 0 core deps · OIDC provenance · MIT)*
Local Code Mode bridge and dual-era MCP server (`--serve-mcp` over stdio and `--http` Streamable HTTP) that collapses upstream MCP tool catalogs into 5 static tools (`run_code`, `read_spill`, `list_tools`, `search_tools`, `describe_tool`), batches `N` MCP (stdio + Streamable HTTP/SSE) or CLI calls into **1 turn**, and enforces default secret redaction, destructive-tool blocking, lossless disk spill, and an optional QuickJS-WASM sandbox.

* **Measured benchmark (`npm run bench`, zero network):** Collapses a 42-tool GitHub+Filesystem MCP catalog from **~5,618 tok (21.9 KB)** to **5 tools / ~1,804 tok (7.0 KB)** (`-68%` at `--catalog-limit 0`, 0 upstream spawns; `-74%` on 120 tools), cuts a 200-tool typed-output pass by **-82%** vs. plain untyped MCP and **-91%** vs. plain MCP with `outputSchema` (`12.5 KB` vs. `141.7 KB`), and shrinks 10× ~4 KB payloads from **10 turns / ~10,321 tok** to **1 turn / ~679 tok** (`-93.4%`).
* **Typed discovery, MCP server & library:** Compiles upstream `inputSchema`/`outputSchema` into compact TypeScript signatures with runtime `structuredContent` LRU inference, zero-dep BM25 `search_tools` + `describe_tool`, MCP `2026-07-28` `outputSchema`/`structuredContent`, embeddable `mcp-code-mode/lib` (`runProgram`), standalone Bun binaries, read-only `--cache`, lazy `Proxy` spawn, `AbortSignal` + `notifications/cancelled`, and POSIX/Windows process-tree cleanup.
* **Host guardrails & optional QuickJS-WASM sandbox (`--sandbox quickjs`):** Default secret redaction (`--redact`) and destructive-tool blocking (`DESTRUCTIVE_TOOL_BLOCKED`), host-only per-run quotas (`QUOTA_*`, `SUBCALL_TIMEOUT`), HMAC-hashed NDJSON audit receipts (`--audit-log`), bounded call traces (`--call-trace-limit`), and opt-in QuickJS-ng WASM isolation (optional peers, core stays **0 deps**) with fail-closed startup, deterministic `SANDBOX_ESCAPE_BLOCKED` traps, nonce-hardened error parity, and host-enforced `--allow-tools`.
* **Execution, setup & CI:** Atomic `--setup` across **20 agent targets** (Claude Code, Claude Desktop, Codex, Cursor, Gemini, Pi, VS Code, Copilot, Windsurf, Roo Code, Cline, Kilo Code, Zed, Kiro, Jan, LM Studio, AnythingLLM Desktop, Chatbox, plus `--direct-node` on Windows), inline `-e` / `stdin` / `--body-file` / ESM execution with `mapBounded`, `0600` disk spill + `spill.read()` / `spill.grep()`, `--install-skill` / `--doctor`, declarative CLI manifests, and 13 CI jobs across Ubuntu, macOS, and Windows × Node 20/22/24 + Bun.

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
