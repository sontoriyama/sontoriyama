# Pol Figuerola (`@sontoriyama`)

**Full-Stack & AI Systems Engineer** · Barcelona, Spain (100% Remote — EU / US / Spain)  
*Browser Runtimes · Real-Time Audio Streaming · AI Agent Tooling (MCP)*

Solo builder of [Vozflow](https://vozflow.dev) (closed-source Chrome MV3 / cloud product), author of [`@sontoriyama/mcp-code-mode`](https://github.com/sontoriyama/mcp-code-mode) (zero-dep OSS agent runtime), and upstream contributor to open-source AI and developer tooling (AWS Labs, Meta, Microsoft, Google, Pydantic AI).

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
| **[`meta/astryx`](https://github.com/meta/astryx)** | TypeScript · React | Synced external `contentEditable` DOM mutations without `input` events in `ChatComposerInput` (`observeContent`, `draftKey` deduplication, regression tests). | [Merged `#15141`](https://github.com/meta/astryx/pull/15141) *(Fixes `#15129`)* |
| **[`meta/astryx`](https://github.com/meta/astryx)** | TypeScript · React | Migrated `DropdownMenu` invoker press listeners to shared `subscribeInput`. | [Merged `#15605`](https://github.com/meta/astryx/pull/15605) |
| **[`microsoft/intelligent-terminal`](https://github.com/microsoft/intelligent-terminal)** | Rust · Windows | Eliminated JSON quoting/escaping corruption in `wt-agent-hooks` (`PreToolUse`) across Windows `cmd`/PowerShell dispatch via quote-free serialization and regression tests. | [Merged `#1407`](https://github.com/microsoft/intelligent-terminal/pull/1407) *(Fixes `#1406`)* |
| **[`google/agentmesh`](https://github.com/google/agentmesh)** | SPIFFE/SPIRE · Docker · OIDC | Authored an end-to-end Docker Compose example (`development/examples/spire-workload-identity/`), verification harness (`run.sh`), and guide (`site/content/docs/guides/spire.md`) exercising JWT-SVID node enrollment, shared-node token exchange, negative-path rejection, and short-lived TTL expiry/renewal via SPIRE's OIDC Discovery Provider. | [Merged `#1161`](https://github.com/google/agentmesh/pull/1161) *(Addresses `#734`)* |
| **[`pydantic/pydantic-ai`](https://github.com/pydantic/pydantic-ai)** | Python · AI SDK | Probed OpenAI Chat Completions behavior and authored pre-flight `ModelRequestRejectedError` guards (with matrix tests and cassettes) for tools + reasoning on GPT-5.4 / GPT-5.6. | [Merged `#14887`](https://github.com/pydantic/pydantic-ai/pull/14887) *(via [`#14369`](https://github.com/pydantic/pydantic-ai/pull/14369))* |
| **[`stablyai/orca`](https://github.com/stablyai/orca)** | TypeScript | Fixed Antigravity session-resume launch recipes to replay only the resolved `--model` flag on follow-ups, preventing empty-model runtime failures. | [Merged `#43217`](https://github.com/stablyai/orca/pull/43217) *(Fixes `#43154`)* |
| **[`Gentleman-Programming/gentle-ai`](https://github.com/Gentleman-Programming/gentle-ai)** | Go | Exposed managed delegation subagents in the OpenCode V2 catalog while keeping internal review roles hidden and preserving user model overrides and legacy install detection. | [Merged `#6133`](https://github.com/Gentleman-Programming/gentle-ai/pull/6133) *(Closes `#5703`)* |
| **[`egdev6/quorb`](https://github.com/egdev6/quorb)** | Rust · Windows | Implemented a Windows 10 compatibility fallback using geometric clipping. | [Merged `#321`](https://github.com/egdev6/quorb/pull/321) |
| **[`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code)** | Docs · MCP | Authored MCP Quick Start guides, configuration specifications, and runnable setup examples for the Qwen-Agent CLI. | [Merged `#796`](https://github.com/QwenLM/qwen-code/pull/796) |

---

### Open-Source AI Agent Tooling — [`@sontoriyama/mcp-code-mode`](https://github.com/sontoriyama/mcp-code-mode) (`v2.33.1`)

Portable zero-dependency MCP/CLI code-mode runtime and context firewall ([npm](https://www.npmjs.com/package/@sontoriyama/mcp-code-mode) · `Node.js >= 20.10` & `Bun` · `0` core deps · OIDC provenance · MIT). Sits on the data plane so agents combine MCP servers, local CLIs, and searchable `0600` disk spills (`spill.grep()` + deterministic BM25 `spill.search()`) in 1 turn without duplicating the host agent loop.

| Area | Verified Evidence (`v2.33.1`) | Link |
| :--- | :--- | :--- |
| **Supply chain** | `0` runtime deps, `0` install scripts, `Node.js >= 20.10` ESM / `Bun`, npm OIDC provenance (`npm run pack:check`) | [`package.json`](https://github.com/sontoriyama/mcp-code-mode/blob/main/package.json) |
| **Isolation & policy** | Fail-closed `--sandbox quickjs` (QuickJS-ng WASM `-s FILESYSTEM=0`), `destructiveHint` deny-by-default, `--policy readonly`, anti-TOCTOU `--allow-exec`, default-on `[redacted]` scrubbing | [`docs/security-threat-model.md`](https://github.com/sontoriyama/mcp-code-mode/blob/main/docs/security-threat-model.md) |
| **Context & spill** | Collapses upstream catalogs to 5 static tools (~1,951 est. tok with `--catalog-limit 0`), private `0600` spills outside the repo (`spill.grep()` / BM25 `spill.search()`), `readOnlyHint` `--cache` | [`src/spill-search.mjs`](https://github.com/sontoriyama/mcp-code-mode/blob/main/src/spill-search.mjs) |
| **Audit & CI** | Offline HMAC-SHA256 NDJSON `--audit-log` (`0600`, no payloads, `verify-audit`), 71 `npm test` files + binary smoke, **14 CI jobs** (Linux/Windows/macOS/Bun/QuickJS) | [`.github/workflows/ci.yml`](https://github.com/sontoriyama/mcp-code-mode/blob/main/.github/workflows/ci.yml) |
| **Published limits** | Direct MCP wins below ~15 real / ~35 synthetic tools (**+73%** overhead at 20 synthetic: 1,951 vs. 1,131 est. tok); `pi` probed negative for MCP bridge; `--sandbox none` is host Node (not a sandbox); `pass@1` task eval not yet measured | [`bench/results/README.md`](https://github.com/sontoriyama/mcp-code-mode/blob/main/bench/results/README.md) |
| **Harness audit** | 9-component runtime audit vs. Anthropic (Mar 2026) & LangChain (Feb 2026), deliberate rejections (no host-loop duplication), and explicit component obsolescence criteria | [`docs/harness-audit.md`](https://github.com/sontoriyama/mcp-code-mode/blob/main/docs/harness-audit.md) |

---

### Core Technical Stack

* **Primary Production Stack:** TypeScript, Bun, Node.js, React 19, Chrome Extensions (Manifest V3, Service Workers, Offscreen API, Web Audio / `AudioWorklet`, OPFS), Elysia, WebSockets / NDJSON, PostgreSQL, Redis / Valkey.
* **AI & Infra:** Gemini API, Whisper (ASR), Model Context Protocol (MCP), Fly.io, Docker, Clerk, Stripe.
* **Upstream Contribution Languages:** Python, Rust, Go.

---

### Contact

Open to **Full-Stack**, **AI Systems**, and **Browser/Runtime Engineering** roles (100% Remote — EU / US / Spain).

* **Product:** [vozflow.dev](https://vozflow.dev)
* **LinkedIn:** [linkedin.com/in/pol-figuerola](https://www.linkedin.com/in/pol-figuerola)
* **Email:** [sontoriyama@gmail.com](mailto:sontoriyama@gmail.com)
