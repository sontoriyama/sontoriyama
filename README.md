# Pol Figuerola (`@sontoriyama`)

**Full-Stack & AI Systems Engineer** · Barcelona, Spain (EU / US Remote)  
*Low-Latency Browser Runtimes · Real-Time Audio Streaming · AI Agent Tooling (MCP)*

I build low-latency web runtimes, Chrome Manifest V3 architectures, and real-time multimodal AI systems, and contribute upstream across AI developer tooling in TypeScript, Python, Rust, and Go.

---

### Flagship Product — [Vozflow](https://vozflow.dev)

Creator and sole engineer behind **[Vozflow](https://vozflow.dev)**, a Chrome Manifest V3 extension and vertically optimized cloud platform delivering real-time **ASR**, **Emotion TTS Streaming**, and **context-aware AI refinement** directly into browser workflows.

* **Low-Latency Browser Audio & MV3 Engine:** Custom `AudioWorklet` processors, zero-copy `Transferable` `ArrayBuffer` messaging, dedicated OPFS workers for off-heap audio buffering, a 24kHz PCM jitter-buffered `AudioStreamPlayer`, deterministic Offscreen teardown, and closed Shadow DOM UI isolation.
* **Emotion TTS Streaming & Adaptive ASR:** Prosodic segmentation with adaptive prefetch over NDJSON for **Emotion TTS Streaming**, paired with real-time ASR and size-tiered payload routing (inline vs File API) backed by `O(1)` RAM multipart disk streaming and strict media validation.
* **Spartan 3-Node Private 6PN Cluster (Fly.io):** Vertically optimized **Bun** + **Elysia** backend running in a sub-GB memory footprint across a 3-node private 6PN topology (app, PostgreSQL, Valkey) with sticky-session routing, distributed rate limiting, two-phase transactional credit escrow, automated Stripe billing/dispute safeguards, EdDSA-ready JWT verification, and `ML-KEM-768 + X25519` post-quantum hybrid encrypted R2 backups (**PostgreSQL**, **Valkey**, **Clerk**, **Stripe**).

---

### Selected Upstream Open-Source Contributions

| Repository | Stack | Verified Impact | PR |
| :--- | :--- | :--- | :--- |
| **[`microsoft/intelligent-terminal`](https://github.com/microsoft/intelligent-terminal)** | Rust · Windows | Eliminated JSON quoting/escaping corruption in `wt-agent-hooks` (`PreToolUse`) across Windows `cmd`/PowerShell dispatch via quote-free serialization, plus regression tests. | [Merged `#1407`](https://github.com/microsoft/intelligent-terminal/pull/1407) *(Fixes `#1406`)* |
| **[`pydantic/pydantic-ai`](https://github.com/pydantic/pydantic-ai)** | Python · AI SDK | Probed OpenAI Chat Completions behavior and authored pre-flight `ModelRequestRejectedError` guards (with matrix tests and cassettes) when combining tools + reasoning on GPT-5.4 / GPT-5.6 models. | [Merged `#14887`](https://github.com/pydantic/pydantic-ai/pull/14887) *(Authored via [`#14369`](https://github.com/pydantic/pydantic-ai/pull/14369), commit `38019f9`)* |
| **[`stablyai/orca`](https://github.com/stablyai/orca)** | TypeScript | Fixed Antigravity session-resume launch recipes to replay only the resolved `--model` flag on follow-ups, preventing empty-model runtime failures. | [Merged `#43217`](https://github.com/stablyai/orca/pull/43217) *(Fixes `#43154`)* |
| **[`Gentleman-Programming/gentle-ai`](https://github.com/Gentleman-Programming/gentle-ai)** | Go | Exposed managed ODD delegation subagents in the OpenCode V2 subagent catalog while keeping review roles hidden and preserving user model overrides and legacy install detection. | [Merged `#6133`](https://github.com/Gentleman-Programming/gentle-ai/pull/6133) *(Closes `#5703`)* |
| **[`egdev6/quorb`](https://github.com/egdev6/quorb)** | Rust · Windows | Implemented a Windows 10 compatibility fallback using geometric clipping. | [Merged `#321`](https://github.com/egdev6/quorb/pull/321) |
| **[`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code)** | Docs · MCP | Authored MCP Quick Start guides, configuration specifications, and runnable setup examples for the Qwen-Agent CLI. | [Merged `#796`](https://github.com/QwenLM/qwen-code/pull/796) |

---

### Open-Source AI Agent Tooling

* **[`agent-maxicodemode`](https://github.com/sontoriyama/agent-maxicodemode)** *(Node.js ≥ 20, `< 25 kB`, zero dependencies, MIT, CI 6/6 across Linux/macOS/Windows)* — Local **Code Mode** runner that collapses N chained **stdio MCP** (`.mcp.json` / `claude_desktop_config.json`) or CLI calls into **1 shell turn** for any coding agent (Claude Code, Cursor, Codex, Command Code, Antigravity, Aider). Includes a zero-dep stdio MCP bridge (lazy `Proxy` spawn, schema compaction, bidirectional JSON-RPC `ping`, `AbortSignal` → `notifications/cancelled`, POSIX/Windows process-tree cleanup), inline `-e` / `stdin` execution, `mapBounded` concurrency, `0600` disk spill + `spill.read()` follow-up filtering, declarative CLI manifests, 27 native tests, and a reproducible benchmark.

---

### Core Technical Stack

* **Primary Production Stack:** TypeScript (Strict ESM), Bun, Node.js, React 19, Chrome Extensions (Manifest V3, Service Workers, Offscreen API, Web Audio / `AudioWorklet`, OPFS), Elysia, WebSockets / NDJSON, PostgreSQL, Redis / Valkey.
* **AI & Infra:** Gemini API, Whisper (ASR), Emotion TTS Streaming, Model Context Protocol (MCP), Fly.io, Docker, Clerk, Stripe.
* **Upstream Contribution Languages:** Python, Rust, Go.

---

### Contact

Open to **Full-Stack**, **AI Systems**, and **Browser/Runtime Engineering** roles (Remote EU/US or Barcelona).

* **Product:** [vozflow.dev](https://vozflow.dev)
* **LinkedIn:** [linkedin.com/in/pol-figuerola](https://www.linkedin.com/in/pol-figuerola)
* **Email:** [sontoriyama@gmail.com](mailto:sontoriyama@gmail.com)
