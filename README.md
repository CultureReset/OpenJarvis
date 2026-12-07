# OpenJarvis (CultureReset fork)

**What it is:** CultureReset's GitHub fork of [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis), the Stanford Hazy Research local-first personal AI framework (Python package `OpenJarvis`, CLI `jarvis`, FastAPI server, Rust extension, React/Tauri UI).
**What it does here:** nothing of its own. I compared this repo's whole file tree with upstream commit `21b53bc` (2026-09-15) and the only file that differs is `README.md`. Every line of code, config and workflow is upstream's.
**Status:** unchanged mirror of upstream as of 2026-09-15; it is behind upstream. No NEXT GENT code is here. It is not what the box runs (see below).

## About this copy (CultureReset)

- **Upstream:** [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis), default branch `main`, Apache-2.0.
- **Sync state:** branched from upstream commit `21b53bc` (2026-09-15). As of 2026-12-07 upstream `main` has far more commits (an earlier check counted 317). This copy has 2 commits that upstream does not have, both README-only: `e9f34a9` (2026-11-11) and `f3d2063` (2026-12-07, this README).
- **Branches on GitHub:** `main`; `claude/repo-code-analysis-y4n1k7` (one commit, 2026-09-29, `ccb4dab`, which only changes `README.md`: 1 insertion, 22 deletions compared with `main`); `docs/readme-overview` (README work).
- **Verification:** `diff -r` of this tree against a fresh checkout of upstream `21b53bc` lists only `README.md`. `tests/mcp` passes here (173 tests) when run with `PYTHONPATH=src pytest tests/mcp` after installing a few Python dependencies.

## Where it fits

In A NEXT GENT, Jarvis is the front door to the box. The copy NODE runs is `openjarvis-node` (a snapshot of upstream `5e5f5ef` plus a two-line MCP `token_env` patch; its `VERSION.md` says it runs from `~/.openjarvis/src` on the machine `steve-MS-7C02`). `nextgent-openjarvis` is the other NEXT GENT fork, with Ghost deploy files. The phone/SMS channel work lives on the `feat/real-sim-channel` branch of `Open-jarvis`, not here. Nothing in this repo mentions the approval gateway, tiers, Paperclip or the Ghost box.

## How it works

`jarvis serve` (`src/openjarvis/cli/serve.py`): `load_config()` reads `~/.openjarvis/config.toml` (home overridable with `OPENJARVIS_HOME` or `XDG_DATA_HOME`, `core/paths.py`); `get_engine()` picks the engine (default config `127.0.0.1:8000`, agent `orchestrator`, `ServerConfig` in `core/config.py`); the engine is wrapped by `InstrumentedEngine` for telemetry; MCP and tool lists are resolved (`mcp/loader.py`, `system/builder.py`); `create_app()` in `server/app.py` mounts the routers and CORS/auth middleware; `check_bind_safety` refuses a non-loopback bind without an API key; then uvicorn serves it. Chat goes through `POST /v1/chat/completions` (`server/routes.py`), which runs the configured agent (`agents/`) with tools (`tools/`) and memory.

## What's inside

**How this README was verified.** The repo has about 2,100 tracked files, most of them unmodified upstream code. I did not read every upstream line. I listed every tracked file, read the module docstring of every Python file by script, collected every registry decorator, CLI registration, FastAPI route decorator and environment-variable read by script, read the manifests (`pyproject.toml`, `Cargo.toml`, `frontend/package.json`, `Makefile`, `render.yaml`, deploy files, workflows) and read in full every file that differs from upstream. Where a statement below is not from one of those, it says "not verified".

### Top level

| Path | Tracked files | Contents |
| --- | --- | --- |
| `src` | 948 | Python package `openjarvis` (see next table). |
| `tests` | 711 | Pytest suite, one folder per package, plus `tests/install/` installer tests. |
| `rust` | 146 | Cargo workspace (17 crates), `Cargo.lock`, `rust-toolchain.toml`. |
| `frontend` | 117 | React/Vite web UI and Tauri desktop shell. |
| `docs` | 98 | MkDocs site sources. |
| `examples` | 30 | Runnable example scripts and configs. |
| `.github` | 22 | Workflows, Dependabot config, issue templates, clone-traffic stats. |
| `scripts` | 16 | Install, quickstart, OAuth, mining and smoke-test scripts. |
| `deploy` | 14 | Docker, systemd, launchd, Windows service and PostHog prep files. |
| `configs` | 12 | Preset `config.toml` files and persona prompts. |
| `assets` | 4 | Logos and demo reel. |
| `desktop` | 2 | Tauri overlay HTML (and, upstream, an Ollama sidecar binary). |
| `.gitignore` | 1 | Ignore rules. |
| `.pre-commit-config.yaml` | 1 | Pre-commit hooks. |
| `CHANGELOG.md` | 1 | Upstream changelog. |
| `CODE_OF_CONDUCT.md` | 1 | Upstream. |
| `CONTRIBUTING.md` | 1 | Upstream contributor guide. |
| `LICENSE` | 1 | Apache-2.0. |
| `Makefile` | 1 | `setup`, `build`, `test`, `lint`, `format` targets. |
| `README.md` | 1 | This file. |
| `REVIEW.md` | 1 | Upstream review notes. |
| `mkdocs.yml` | 1 | Docs site config. |
| `pyproject.toml` | 1 | Package definition. |
| `render.yaml` | 1 | Render blueprint. |
| `uv.lock` | 1 | Python lockfile. |

### Python package `src/openjarvis/`

| Package under `src/openjarvis/` | Files | What it holds |
| --- | --- | --- |
| `a2a/` | 5 | Google Agent-to-Agent protocol: types (`protocol.py`), client, server (`/.well-known/agent.json`, `/a2a/tasks` descriptors), `A2AAgentTool`. |
| `agents/` | 73 | Agent implementations and the managed-agent runtime (`executor.py`, `manager.py`, `scheduler.py`, `loop_guard.py`, `tool_resolver.py`), `hybrid/` local+cloud paradigms, `templates/*.toml`, `claude_code_runner/` (Node bridge). |
| `analytics/` | 7 | Anonymous PostHog usage analytics: client, identity, redaction, event registry, event-bus bridge. |
| `bench/` | 6 | Inference benchmarks: latency, throughput, energy. |
| `channels/` | 38 | Messaging adapters on one `BaseChannel` contract; `whatsapp_baileys_bridge/` is a Node/TypeScript bridge. |
| `cli/` | 56 | The Click-based `jarvis` command and its sub-commands (one `*_cmd.py` per group). |
| `connectors/` | 41 | Data-source connectors (Gmail, Drive, Calendar, Notion, Slack, iMessage, Apple apps, Oura, Strava, ...) plus the ingestion pipeline: `store.py` (SQLite/FTS5 KnowledgeStore), `chunker.py`, `embeddings.py`, `hybrid_search.py`, `retriever.py`, `sync_engine.py`, `scheduler.py`, `oauth.py`. |
| `core/` | 8 | Config loading and hardware detection (`config.py`), registries (`registry.py`), event bus (`events.py`), shared types, credentials, home-directory paths, utilities. |
| `daemon/` | 4 | Gateway, service and session-expiry helpers for `jarvis start|stop|status`. |
| `engine/` | 18 | Inference-engine backends behind `EngineRegistry`: Ollama, cloud (OpenAI/Anthropic/Google/OpenRouter style), LiteLLM, NIM, gemma.cpp, Apple FM, a multi-engine router, and a data-driven set of OpenAI-compatible engines. |
| `evals/` | 319 | Evaluation framework: `datasets/`, `scorers/`, `backends/`, `execution/`, `trackers/`, `environments/`, and `configs/` (TOML run configs). Entry point `openjarvis-eval`. |
| `intelligence/` | 2 | Built-in model catalog (`model_catalog.py`). |
| `learning/` | 83 | Routing policies (`routing/`), trace-driven optimisation (`optimize/`), spec search (`spec_search/`), LoRA training (`training/`), orchestrator learning (`intelligence/orchestrator/`). |
| `mcp/` | 6 | Model Context Protocol layer: JSON-RPC protocol types, client, server, transports and `loader.py` (load MCP servers from `[tools.mcp]` config). |
| `memory/` | 4 | Persistent long-term memory: extractor, service, store. |
| `mining/` | 16 | Pearl mining subsystem (CPU, vLLM and experimental Apple-MPS providers, Docker orchestration, telemetry). |
| `operators/` | 8 | Persistent scheduled operators: manifest loader, manager, `data/*.toml`. |
| `prompt/` | 2 | System-prompt builder. |
| `recipes/` | 23 | Composable TOML recipes and operator manifests (`data/`). |
| `sandbox/` | 4 | Container and WASM (Wasmtime) sandboxes for isolated agent execution. |
| `scheduler/` | 4 | Cron/interval/once task scheduler with SQLite persistence and MCP tools. |
| `security/` | 20 | Guardrails: secret/PII scanners, prompt-injection scanner, SSRF guard, file-sensitivity policy, taint tracking, RBAC capabilities, rate limiter, Merkle-chained audit log, Ed25519 manifest signing, subprocess sandbox, boundary guard. |
| `server/` | 26 | FastAPI app (`app.py`), OpenAI-compatible routes (`routes.py`), extended API routes, auth and security middleware, webhooks, channel bridge, SSE/WebSocket bridges, connectors, digest, upload and research routers. |
| `sessions/` | 3 | Cross-channel persistent sessions and compression. |
| `skills/` | 38 | Skill system: TOML skills (`data/`), loader/parser/executor/manager, importers for Hermes, OpenClaw and GitHub sources, trust tiers. |
| `speech/` | 11 | Speech-to-text (faster-whisper, OpenAI Whisper, Deepgram) and text-to-speech (Kokoro, OpenAI, Cartesia) backends. |
| `system/` | 7 | `JarvisSystem` and the config-driven `SystemBuilder` that wires engine, agents, tools, MCP, channels and memory together. |
| `telemetry/` | 19 | SQLite telemetry store, instrumented engine wrapper, GPU/CPU energy monitors (NVIDIA, AMD, Apple, RAPL), FLOPs/MFU and latency metrics. |
| `templates/` | 18 | Pre-configured agent manifests (`data/*.toml`). |
| `tools/` | 66 | Built-in tools behind `ToolRegistry` plus `storage/` memory backends (BM25, dense, FAISS, ColBERT, hybrid, SQLite/FTS5, knowledge graph) and TOML tool templates. |
| `traces/` | 4 | Interaction-level trace collection, SQLite store and analysis. |
| `workflow/` | 6 | DAG workflow graph, builder, loader and engine. |
| `sdk.py`, `_rust_bridge.py`, `__init__.py` | 3 | High-level Python SDK; the single bridge to the Rust extension `openjarvis_rust`. |

### Registered components

Registered by decorator in `src/openjarvis` (collected by script from `*Registry.register("...")` calls):

- **Agents (22):** `advisors`, `archon`, `baseline_cloud`, `baseline_local`, `claude_code`, `conductor`, `deep_research`, `mini_swe_agent`, `minions`, `monitor_operative`, `morning_digest`, `native_openhands`, `native_react`, `opencode`, `openhands`, `operative`, `orchestrator`, `proactive`, `rlm`, `simple`, `skillorchestra`, `toolorchestra`
- **Channels (30):** `bluebubbles`, `discord`, `email`, `feishu`, `gmail`, `google_chat`, `irc`, `line`, `mastodon`, `matrix`, `mattermost`, `messenger`, `nostr`, `reddit`, `rocketchat`, `sendblue`, `signal`, `slack`, `teams`, `telegram`, `twilio`, `twitch`, `twitter`, `viber`, `webchat`, `webhook`, `whatsapp`, `whatsapp_baileys`, `xmpp`, `zulip`
- **Inference engines (16):** `afm`, `apple_fm`, `cloud`, `exo`, `gemma_cpp`, `lemonade`, `litellm`, `llamacpp`, `lmstudio`, `mlx`, `nexa`, `nim`, `ollama`, `sglang`, `uzu`, `vllm` (the OpenAI-compatible ones, `vllm`, `sglang`, `llamacpp`, `mlx`, `lmstudio`, `exo`, `nexa`, `uzu`, `apple_fm`, `lemonade`, come from the table in `engine/openai_compat_engines.py`)
- **Memory backends (8):** `bm25`, `colbert`, `dense`, `faiss`, `hybrid`, `knowledge`, `knowledge_graph`, `sqlite`
- **Tools (64):** `agent_kill`, `agent_list`, `agent_send`, `agent_spawn`, `apply_patch`, `audio_transcribe`, `browser_axtree`, `browser_click`, `browser_extract`, `browser_navigate`, `browser_screenshot`, `browser_type`, `calculator`, `calendar_search`, `calendar_upcoming`, `cancel_scheduled_task`, `channel_list`, `channel_send`, `channel_status`, `check_permission`, `code_interpreter`, `code_interpreter_docker`, `db_query`, `digest_collect`, `docker_shell_exec`, `execute_pending_actions`, `file_read`, `file_write`, `get_pending_actions`, `get_weather`, `git_commit`, `git_diff`, `git_log`, `git_status`, `http_request`, `image_generate`, `kg_add_entity`, `kg_add_relation`, `kg_neighbors`, `kg_query`, `knowledge_search`, `knowledge_sql`, `list_scheduled_tasks`, `llm`, `memory_index`, `memory_manage`, `memory_retrieve`, `memory_search`, `memory_store`, `pause_scheduled_task`, `pdf_extract`, `queue_action`, `record_decision`, `repl`, `resume_scheduled_task`, `retrieval`, `scan_chunks`, `schedule_task`, `shell_exec`, `skill_manage`, `text_to_speech`, `think`, `user_profile_manage`, `web_search`

### CLI commands

Registered in `src/openjarvis/cli/__init__.py` (entry point `jarvis`): `jarvis add`, `jarvis agents`, `jarvis ask`, `jarvis auth`, `jarvis bench`, `jarvis channel`, `jarvis channels`, `jarvis chat`, `jarvis compose`, `jarvis config`, `jarvis connect`, `jarvis deep-research-setup`, `jarvis digest`, `jarvis doctor`, `jarvis eval`, `jarvis feedback`, `jarvis gateway`, `jarvis host`, `jarvis init`, `jarvis memory`, `jarvis mine`, `jarvis model`, `jarvis operators`, `jarvis optimize`, `jarvis pearl`, `jarvis quickstart`, `jarvis registry`, `jarvis research`, `jarvis restart`, `jarvis scan`, `jarvis scheduler`, `jarvis self-update`, `jarvis serve`, `jarvis skill`, `jarvis start`, `jarvis status`, `jarvis stop`, `jarvis telemetry`, `jarvis tool`, `jarvis tunnel`, `jarvis vault`, `jarvis workflow`. `jarvis` with no argument starts chat (`chat-simple` agent by default, per the upstream README).

### HTTP surface

Collected by script from the FastAPI decorators in `src/openjarvis/server/*.py` (router prefixes resolved). `/v1/*`, `/api/*` and `/metrics` need `Authorization: Bearer <OPENJARVIS_API_KEY>` when a key is set (`server/auth_middleware.py`); `/health` and the UI stay open; webhooks use per-channel signature checks.

- `agent_manager_routes.py`: `GET /v1/managed-agents`; `POST /v1/managed-agents`; `GET /v1/managed-agents/{agent_id}`; `PATCH /v1/managed-agents/{agent_id}`; `DELETE /v1/managed-agents/{agent_id}`; `POST /v1/managed-agents/{agent_id}/pause`; `POST /v1/managed-agents/{agent_id}/resume`; `POST /v1/managed-agents/{agent_id}/run`; `POST /v1/managed-agents/{agent_id}/recover`; `GET /v1/managed-agents/{agent_id}/tasks`; `POST /v1/managed-agents/{agent_id}/tasks`; `GET /v1/managed-agents/{agent_id}/tasks/{task_id}`; `PATCH /v1/managed-agents/{agent_id}/tasks/{task_id}`; `DELETE /v1/managed-agents/{agent_id}/tasks/{task_id}`; `GET /v1/managed-agents/{agent_id}/channels`; `POST /v1/managed-agents/{agent_id}/channels`; `DELETE /v1/managed-agents/{agent_id}/channels/{binding_id}`; `GET /v1/managed-agents/{agent_id}/messages`; `POST /v1/managed-agents/{agent_id}/messages`; `GET /v1/managed-agents/{agent_id}/state`; `GET /v1/managed-agents/{agent_id}/learning`; `POST /v1/managed-agents/{agent_id}/learning/run`; `GET /v1/managed-agents/{agent_id}/traces`; `GET /v1/managed-agents/{agent_id}/traces/{trace_id}`; `GET /v1/templates`; `POST /v1/templates/{template_id}/instantiate`; `GET /v1/agents/errors`; `GET /v1/agents/health`; `GET /v1/recommended-model`; `GET /v1/tools`; `POST /v1/tools/{tool_name}/credentials`; `DELETE /v1/tools/{tool_name}/credentials/{key}`; `GET /v1/tools/{tool_name}/credentials/status`; `POST /v1/channels/sendblue/verify`; `POST /v1/channels/sendblue/register-webhook`; `POST /v1/channels/sendblue/test`; `GET /v1/channels/sendblue/health`
- `analytics_routes.py`: `GET /v1/analytics/identity`
- `api_routes.py`: `GET /v1/agents`; `POST /v1/agents`; `DELETE /v1/agents/{agent_id}`; `POST /v1/agents/{agent_id}/message`; `POST /v1/memory/store`; `POST /v1/memory/search`; `GET /v1/memory/stats`; `GET /v1/memory/config`; `POST /v1/memory/index`; `GET /v1/traces`; `GET /v1/traces/{trace_id}`; `GET /v1/telemetry/stats`; `GET /v1/telemetry/energy`; `GET /v1/skills`; `POST /v1/skills`; `DELETE /v1/skills/{skill_name}`; `GET /v1/sessions`; `GET /v1/sessions/{session_id}`; `GET /v1/budget`; `PUT /v1/budget/limits`; `GET /metrics`; `WEBSOCKET /v1/chat/stream`; `GET /v1/learning/stats`; `GET /v1/learning/policy`; `POST /v1/speech/transcribe`; `GET /v1/speech/health`; `POST /v1/feedback`; `GET /v1/feedback/stats`; `GET /v1/optimize/runs`; `GET /v1/optimize/runs/{run_id}`; `POST /v1/optimize/runs`
- `app.py`: `GET /{full_path:path}`
- `approval_routes.py`: `GET /v1/approvals/pending`; `POST /v1/approvals/{action_id}/approve`; `POST /v1/approvals/{action_id}/deny`
- `comparison.py`: `GET /comparison`
- `connectors_router.py`: `GET /v1/connectors`; `GET /v1/connectors/{connector_id}`; `POST /v1/connectors/{connector_id}/connect`; `POST /v1/connectors/{connector_id}/disconnect`; `GET /v1/connectors/{connector_id}/oauth/start`; `GET /v1/connectors/{connector_id}/oauth/callback`; `POST /v1/connectors/{connector_id}/sync`; `GET /v1/connectors/{connector_id}/sync`
- `dashboard.py`: `GET /dashboard`
- `digest_routes.py`: `GET /api/digest`; `GET /api/digest/audio`; `POST /api/digest/generate`; `GET /api/digest/history`; `GET /api/digest/schedule`; `POST /api/digest/schedule`
- `research_router.py`: `POST /api/research`
- `routes.py`: `POST /v1/chat/completions`; `GET /v1/models`; `POST /v1/models/pull`; `DELETE /v1/models/{model_name:path}`; `POST /v1/cloud/reload`; `GET /v1/savings`; `POST /v1/telemetry/reset`; `GET /v1/info`; `GET /health`; `GET /v1/channels`; `POST /v1/channels/send`; `GET /v1/channels/status`; `GET /v1/security/scan`
- `upload_router.py`: `POST /v1/connectors/upload/ingest`; `POST /v1/connectors/upload/ingest/files`
- `webhook_routes.py`: `POST /webhooks/twilio`; `POST /webhooks/bluebubbles`; `GET /webhooks/whatsapp`; `POST /webhooks/whatsapp`; `POST /webhooks/sendblue`
- `ws_bridge.py`: `WEBSOCKET /v1/agents/events`

### Rust workspace

`rust/` is a Cargo workspace of 17 crates (`rust/Cargo.toml`), exposed to Python as the `openjarvis_rust` module by `openjarvis-python` (PyO3, built with maturin). `src/openjarvis/_rust_bridge.py` is the single import point, and many modules require it: the one test I tried outside `tests/mcp` (`tests/core/test_rust_bridge.py`) fails without the compiled module.

| Crate | Source files | Doc line |
| --- | --- | --- |
| `openjarvis-core` | 8 | foundation types, registry, config, event bus |
| `openjarvis-engine` | 10 | inference engine primitive |
| `openjarvis-agents` | 10 | pluggable agent logic |
| `openjarvis-tools` | 21 | BaseTool trait, ToolExecutor, built-in tools, storage backends |
| `openjarvis-learning` | 23 | router policies, bandits, GRPO, trace-driven learning |
| `openjarvis-telemetry` | 9 | InstrumentedEngine, TelemetryStore, energy monitoring |
| `openjarvis-traces` | 4 | interaction-level recording and analysis |
| `openjarvis-security` | 11 | scanners, RBAC, taint tracking, audit, SSRF |
| `openjarvis-mcp` | 3 | MCP JSON-RPC server/client |
| `openjarvis-python` | 18 | PyO3 bridge (about 50 Rust classes to Python) |
| `openjarvis-sessions`, `-workflow`, `-skills`, `-recipes`, `-templates`, `-a2a`, `-scheduler` | 1 each | session, workflow DAG, skill manifests, recipes, templates, A2A types, scheduler |

### Frontend and desktop app

`frontend/` (package `openjarvis-chat`) is a React 19 + Vite + Tailwind single-page app that is also the Tauri desktop shell (`frontend/src-tauri/`: `src/lib.rs`, `src/main.rs`, `tauri.conf.json`, `capabilities/default.json`, icons, `scripts/download-ollama.sh`). Scripts in `frontend/package.json`: `dev` (vite), `build` (`tsc -b && vite build`), `build:tauri`, `preview`, `tauri`, `test` (vitest). `frontend/src/App.tsx` routes: `/` Chat, `/dashboard`, `/settings`, `/get-started`, `/data-sources`, `/agents`, `/logs` (pages in `src/pages/`). Components: `Chat/`, `Dashboard/`, `Desktop/`, `Sidebar/`, `setup/`, `ui/`, plus `ApprovalBell`, `CommandPalette`, `InferenceSourceSetup`, `Layout`, `OptInModal`, `SetupScreen`, `SystemPulse`. `src/lib/api.ts` is the HTTP client (SSE in `sse.ts`, agent events in `useAgentEvents.ts`). Env names read by the frontend: `VITE_API_URL`, `VITE_OPENJARVIS_API_KEY`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` (savings leaderboard; empty disables it). The build writes into `src/openjarvis/server/static` so the Python server serves the SPA (`GET /{full_path}` fallback in `server/app.py`).

### Deploy and scripts

- `deploy/docker/`: `Dockerfile` (multi-stage; pinned base images; builds the frontend, then the server), `Dockerfile.gpu`, `Dockerfile.gpu.rocm`, `Dockerfile.sandbox`, `docker-compose.yml`, NVIDIA and ROCm compose overrides, `.env.example`.
- `deploy/systemd/openjarvis.service`: runs `jarvis serve --host 0.0.0.0 --port 8000` as user `openjarvis`, with `EnvironmentFile=/etc/openjarvis/env` that must define `OPENJARVIS_API_KEY` (non-loopback binds need a key), plus sandboxing options.
- `deploy/launchd/com.openjarvis.plist` (macOS), `deploy/windows/` (`install.ps1`, `jarvis-service.ps1`, README), `deploy/posthog/posthog-hetzner-prep.sh`.
- `render.yaml`: Render blueprint, `serve --host 0.0.0.0 --port 10000 --engine cloud --model gpt-4o-mini`, health check `/health`, env `PORT`, `OPENJARVIS_API_KEY` (generated), `OPENAI_API_KEY`.
- `scripts/install/` (`install.sh`, `install-rust.sh`, `jarvis-wrapper.sh`, `jarvis-uninstall.sh`, `pull-model.sh`, `bg-orchestrator.sh`, `build-extension.sh`), `scripts/quickstart.sh`, `scripts/oauth_all.py`, `scripts/index_docs.py`, `scripts/setup-energy-monitor.sh`, `scripts/smoke_framework_comparison.sh`, `scripts/bump-desktop-version.sh`, `scripts/pearl/`, `scripts/mining/`.

### CI

`.github/workflows/`: `ci.yml` (CI), `frontend.yml`, `docs.yml` (MkDocs deploy), `desktop.yml` (Tauri build and release), `pypi-publish.yml`, `autotag.yml`, `bash-tests.yml` and `installer-integration.yml` (installer tests), `claude-issues.yml` and `claude-review.yml` (Claude issue-fix and PR-review bots), `take-assign.yml`, `track-clones.yml` (daily clone-traffic statistics into `.github/clone-stats/`, needs secret `TRAFFIC_TOKEN`). Also `.github/dependabot.yml`, `CODEOWNERS`, issue templates.

### Docs, examples, configs, tests

- `docs/` (98 to 99 Markdown files and assets for MkDocs: `architecture/`, `getting-started/`, `user-guide/` (26), `tutorials/`, `deployment/`, `design/`, `development/`, `showcase/`), `mkdocs.yml`.
- `examples/` (Python demos such as `browser_assistant`, `code_companion`, `daily_digest`, `deep_research`, `doc_qa`, `messaging_hub`, `multi_model_router`, `scheduled_ops`, `security_scanner`, `twitter_bot`).
- `configs/openjarvis/` (`config.toml`, `examples/*.toml` presets: `chat-simple`, `code-assistant`, `deep-research`, `full-system-access`, `morning-digest-{linux,mac,minimal}`, `scheduled-monitor`, `spec-search-quickstart`; `prompts/personas/{jarvis,neutral}.md`).
- `desktop/src-tauri/` (overlay HTML for the desktop app), `assets/` (logos, demo reel), `tests/` (pytest suite grouped by package, plus `tests/install/` bats-style installer tests), `CHANGELOG.md`, `REVIEW.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE` (Apache-2.0), `.pre-commit-config.yaml`.

### Environment variable names read by the Python code

Collected by script from `os.environ.get`, `os.getenv` and `os.environ[...]` in `src/openjarvis` outside `evals/` (names only; most are optional provider or channel credentials):

```
ANTHROPIC_API_KEY ARCHON_SRC BLUEBUBBLES_PASSWORD BLUEBUBBLES_URL CARTESIA_API_KEY CARTESIA_LANGUAGE
CUDA_VISIBLE_DEVICES DEEPGRAM_API_KEY DEEPSEEK_API_KEY DISCORD_BOT_TOKEN EMAIL_PASSWORD EMAIL_USERNAME
FEISHU_APP_ID FEISHU_APP_SECRET GEMINI_API_KEY GEMMA_CPP_MODEL_PATH GEMMA_CPP_MODEL_TYPE GEMMA_CPP_NUM_THREADS
GEMMA_CPP_TOKENIZER_PATH GMAIL_CREDENTIALS_PATH GMAIL_TOKEN_PATH GOOGLE_API_KEY GOOGLE_CHAT_WEBHOOK_URL
IRC_NICK IRC_PASSWORD IRC_PORT IRC_SERVER JARVIS_BACKEND_API_KEY JARVIS_BACKEND_BASE_URL JARVIS_NUM_CTX
JARVIS_SKIP_MODEL_PICK JARVIS_SKIP_RUNTIME_PANEL LINE_CHANNEL_ACCESS_TOKEN LINE_CHANNEL_SECRET LLAMACPP_PATH
LLAMA_CPP_DIR LLM_API_KEY MASTODON_ACCESS_TOKEN MASTODON_API_BASE_URL MATRIX_ACCESS_TOKEN MATRIX_HOMESERVER
MATTERMOST_TOKEN MATTERMOST_URL MESSENGER_ACCESS_TOKEN MINIMAX_API_KEY NIM_API_KEY NIM_HOST NOSTR_PRIVATE_KEY
NOSTR_RELAYS OJ_CONDUCTOR_DISABLE_ANTHROPIC OJ_CONDUCTOR_DISABLE_GEMINI OJ_CONDUCTOR_DISABLE_OPENAI
OJ_CONDUCTOR_DISABLE_OPENROUTER OJ_OPENROUTER_MAX_CONCURRENT OJ_OPENROUTER_RPM OLLAMA_HOST OPENAI_API_KEY
OPENAI_CODEX_API_KEY OPENAI_CODEX_BASE_URL OPENCODE_SERVER_PASSWORD OPENJARVIS_API_KEY OPENJARVIS_CONFIG
OPENJARVIS_GAIA_JUDGE_MODEL OPENJARVIS_HOME OPENJARVIS_HYBRID_ENERGY OPENJARVIS_HYBRID_EXPERIMENTS_DIR
OPENJARVIS_HYBRID_REGISTRY_DIR OPENJARVIS_HYBRID_TASK_TIMEOUT_S OPENJARVIS_WEB_SEARCH_ENGINE
OPENJARVIS_WORKSPACE OPENROUTER_API_KEY PEARL_HOME REDDIT_CLIENT_ID REDDIT_CLIENT_SECRET REDDIT_PASSWORD
REDDIT_USERNAME REDDIT_USER_AGENT ROCKETCHAT_AUTH_TOKEN ROCKETCHAT_PASSWORD ROCKETCHAT_URL ROCKETCHAT_USER
ROCKETCHAT_USER_ID SENDBLUE_API_KEY_ID SENDBLUE_API_SECRET_KEY SENDBLUE_FROM_NUMBER SIGNAL_API_URL
SIGNAL_PHONE_NUMBER SLACK_APP_TOKEN SLACK_BOT_TOKEN SWEBENCH_TIMEOUT_S TAVILY_API_KEY TEAMS_APP_ID
TEAMS_APP_PASSWORD TEAMS_SERVICE_URL TELEGRAM_BOT_TOKEN TWILIO_ACCOUNT_SID TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER TWITCH_ACCESS_TOKEN TWITCH_CHANNELS TWITCH_CLIENT_ID TWITCH_NICK TWITTER_ACCESS_SECRET
TWITTER_ACCESS_TOKEN TWITTER_API_KEY TWITTER_API_SECRET TWITTER_BEARER_TOKEN TWITTER_BOT_USER_ID
VIBER_AUTH_TOKEN VIBER_BOT_AVATAR VIBER_BOT_NAME WHATSAPP_ACCESS_TOKEN WHATSAPP_APP_SECRET
WHATSAPP_PHONE_NUMBER_ID WHATSAPP_VERIFY_TOKEN XDG_DATA_HOME XMPP_JID XMPP_PASSWORD XMPP_PORT XMPP_SERVER
YOUDOTCOM_API_KEY ZULIP_API_KEY ZULIP_EMAIL ZULIP_RC ZULIP_SITE
```

The evaluation code (`src/openjarvis/evals/`) reads more, for benchmark setups: GITLAB, HERMES_AGENT_PATH, HUGGINGFACE_HUB_TOKEN, JARVIS_ALLOW_COMMIT_DRIFT, JUDGE_MODEL, MAP, OPENJARVIS_TAUBENCH_TRIALS, PINCHBENCH_KEEP_WORKSPACES, REDDIT, SECRET_KEY, SHOPPING, SHOPPING_ADMIN, SNOW_INSTANCE_URL, SWEBENCH_BACKEND, TBV21_REPO_DIR, WEBHOOK_SECRET, WIKIPEDIA.

## Run / test

Upstream's own commands (from `Makefile` and `pyproject.toml`):

```bash
make setup    # uv sync --extra dev --extra framework-comparison --extra server
make build    # uv run maturin develop --manifest-path rust/crates/openjarvis-python/Cargo.toml
make test     # build, then uv run pytest tests/ -n auto -q --tb=short -m "not live and not cloud and not hub"
make lint     # ruff check + ruff format --check on src/ and tests/
jarvis serve  # OpenAI-compatible API server; defaults to 127.0.0.1:8000 (ServerConfig in core/config.py)
```

`pyproject.toml`: package `OpenJarvis` (hatchling + hatch-vcs), Python `>=3.10,<3.14`, console scripts `jarvis = openjarvis.cli:main` and `openjarvis-eval = openjarvis.evals.cli:main`. There are optional extras (56 in `pyproject.toml`) (for example `server`, `dev`, `inference-cloud`, `inference-litellm`, `memory-faiss`, `speech`, `browser`, `sandbox-docker`, many `channel-*`).

What I ran: `PYTHONPATH=src python -m pytest tests/mcp -q` gave 173 passed. The rest of the suite needs the compiled Rust module (`openjarvis_rust`), which I did not build, so it was not run. Frontend tests (`npm test`) were not run.

## Last month

Commits on `main` since 2026-11-07: `e9f34a9` (2026-11-11) added a short CultureReset note to the top of the README; `f3d2063` (2026-12-07) replaced it with the README block you are reading. No code, config, lockfile or workflow changed.

## Gaps and risks

- Behind upstream by months; security fixes and features since 2026-09-15 are missing.
- Two other copies of the same code exist (`Open-jarvis`, `nextgent-openjarvis`) plus `openjarvis-node`, which is the one the box runs. This repo adds nothing to them.
- `.github/workflows/track-clones.yml` needs the secret `TRAFFIC_TOKEN` and is scheduled daily at 06:00 UTC here (cron in the workflow), so it presumably fails without it (the sibling `Open-jarvis` added a guard for this; not verified on this repo's Actions history).
- `desktop/src-tauri/binaries/` holds a large macOS Ollama sidecar binary (`ollama-aarch64-apple-darwin`, 74 MB on disk).
- No secrets found by path in changed files (there are none); upstream tests only reference provider key variable names.

---

<div align="center">
  <img alt="OpenJarvis" src="assets/OpenJarvis_Horizontal_Logo.png" width="400">

  <p><i>Personal AI, On Personal Devices.</i></p>

  <p>
    <a href="https://arxiv.org/abs/2605.17172"><img src="https://img.shields.io/badge/arXiv-2605.17172-b31b1b.svg" alt="arXiv"></a>
    <a href="https://openjarvis.stanford.edu/"><img src="https://img.shields.io/badge/project-OpenJarvis-blue" alt="Project"></a>
    <a href="https://open-jarvis.github.io/OpenJarvis/"><img src="https://img.shields.io/badge/docs-mkdocs-blue" alt="Docs"></a>
    <img src="https://img.shields.io/badge/python-%3E%3D3.10-blue" alt="Python">
    <img src="https://img.shields.io/badge/license-Apache%202.0-green" alt="License">
    <a href="https://discord.gg/CMVBmDQ5Fj"><img src="https://img.shields.io/badge/discord-join-7289da?logo=discord&logoColor=white" alt="Discord"></a>
    <a href="https://x.com/OpenJarvisAI"><img src="https://img.shields.io/badge/X-@OpenJarvisAI-black?logo=x&logoColor=white" alt="X / Twitter"></a>
  </p>
</div>

---

<div align="center">
  <img alt="OpenJarvis demo reel" src="assets/openjarvis_demo_reel.webp" width="75%">
</div>

---

> **[Documentation](https://open-jarvis.github.io/OpenJarvis/)**
>
> **[Project Site](https://openjarvis.stanford.edu/)**
>
> **[Paper](https://arxiv.org/abs/2605.17172)**
>
> **[Leaderboard](https://open-jarvis.github.io/OpenJarvis/leaderboard/)**
>
> **[Roadmap](https://open-jarvis.github.io/OpenJarvis/development/roadmap/)**

## Why OpenJarvis?

Personal AI agents are exploding in popularity, but nearly all of them still route intelligence through cloud APIs. Your "personal" AI continues to depend on someone else's server. At the same time, our [Intelligence Per Watt](https://www.intelligence-per-watt.ai/) research showed that local language models already handle 88.7% of single-turn chat and reasoning queries, with intelligence efficiency improving 5.3× from 2023 to 2025. The models and hardware are increasingly ready. What has been missing is the software stack to make local-first personal AI practical.

OpenJarvis is that stack. It is a framework for local-first personal AI, built around three core ideas: shared primitives for building on-device agents; evaluations that treat energy, FLOPs, latency, and dollar cost as first-class constraints alongside accuracy; and a learning loop that improves models using local trace data. The goal is simple: make it possible to build personal AI agents that run locally by default, calling the cloud only when truly necessary. OpenJarvis aims to be both a research platform and a production foundation for local AI, in the spirit of PyTorch.

## Installation

Pick your platform and run one command. Each installer handles [uv](https://docs.astral.sh/uv/), the Python venv, Ollama, and a starter model — about 3 minutes on broadband.

| Platform | One-liner |
|---|---|
| **macOS · Linux · WSL2** | `curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh \| bash` |
| **Native Windows** | `irm https://open-jarvis.github.io/OpenJarvis/install.ps1 \| iex` |
| **Desktop GUI** | Download `.exe` / `.dmg` / `.deb` / `.rpm` / `.AppImage` from the [latest release](https://github.com/open-jarvis/OpenJarvis/releases) |

Then `jarvis` to start. The Rust extension and larger models continue downloading in the background; `jarvis doctor` shows status.

Platform-specific notes (WSL2 setup, native-Windows scheduled-task service, desktop prerequisites, manual / contributor install): see the [installation docs](https://open-jarvis.github.io/OpenJarvis/getting-started/install/).

## Quick Start

```bash
jarvis                          # start chatting (default: chat-simple)
jarvis init --preset <name> --force  # replace config with a starter preset
```

> Prefix `jarvis ...` with `uv run`, or `source .venv/bin/activate` first.

| Preset | What it does |
|---|---|
| `morning-digest-mac` / `morning-digest-linux` / `morning-digest-minimal` | Spoken daily briefing from email, calendar, health, news |
| `deep-research` | Multi-hop research across indexed docs with citations |
| `code-assistant` | Agent with code execution, file I/O, and shell access |
| `scheduled-monitor` | Stateful agent on a schedule with memory |
| `chat-simple` | Lightweight conversation, no tools |

Example:

```bash
jarvis init --preset morning-digest-mac --force
jarvis connect gdrive          # one OAuth covers Gmail / Calendar / Tasks
jarvis digest --fresh          # generate and play your first briefing
```

Per-preset deep dives: [morning digest](https://open-jarvis.github.io/OpenJarvis/user-guide/morning-digest/) · [deep research](https://open-jarvis.github.io/OpenJarvis/user-guide/deep-research/) · [code assistant](https://open-jarvis.github.io/OpenJarvis/user-guide/code-assistant/) · [scheduled monitor](https://open-jarvis.github.io/OpenJarvis/user-guide/scheduled-monitor/) · [chat simple](https://open-jarvis.github.io/OpenJarvis/user-guide/chat-simple/) · or the full [quickstart guide](https://open-jarvis.github.io/OpenJarvis/getting-started/quickstart/).

### Skills

Skills teach agents how to better use tools and improve their reasoning. Every skill is a tool — agents discover them from a catalog and invoke them on demand.

```bash
# Install skills from public sources
jarvis skill install hermes:arxiv
jarvis skill sync hermes --category research

# Use skills with any agent
jarvis ask "Use the code-explainer skill to explain this Python code: for i in range(5): print(i*2)"

# Optimize skills from your trace history
jarvis optimize skills --policy dspy

# Benchmark the impact
jarvis bench skills --max-samples 5 --seeds 42
```

Import from [Hermes Agent](https://github.com/NousResearch/hermes-agent) (~150 skills), [OpenClaw](https://github.com/openclaw/skills) (~13,700 community skills), or any GitHub repo. Skills follow the [agentskills.io](https://agentskills.io/specification) open standard.

See the [Skills User Guide](https://open-jarvis.github.io/OpenJarvis/user-guide/skills/) and [Skills Tutorial](https://open-jarvis.github.io/OpenJarvis/tutorials/skills-workflow/) for details.

### Built-in Agents

OpenJarvis ships with eight built-in agents across three execution modes (on-demand, scheduled, continuous):

| Agent | Type | What it does |
|-------|------|-------------|
| `morning_digest` | Scheduled | Daily briefing from email, calendar, health, news — with TTS audio |
| `deep_research` | On-demand | Multi-hop research with citations across web and local docs |
| `monitor_operative` | Continuous | Long-horizon monitoring with memory, compression, and retrieval |
| `orchestrator` | On-demand | Multi-turn reasoning with automatic tool selection |
| `native_react` | On-demand | ReAct (Thought-Action-Observation) loop agent |
| `operative` | Continuous | Persistent autonomous agent with state management |
| `native_openhands` | On-demand | CodeAct — generates and executes Python code |
| `simple` | On-demand | Single-turn chat, no tools |

See the [User Guide](https://open-jarvis.github.io/OpenJarvis/user-guide/morning-digest/) and [Tutorials](https://open-jarvis.github.io/OpenJarvis/tutorials/) for detailed setup instructions.

Full documentation — including Docker deployment, cloud engines, development setup, and tutorials — at **[open-jarvis.github.io/OpenJarvis](https://open-jarvis.github.io/OpenJarvis/)**.

## Community

- **GitHub:** [github.com/open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis)
- **Discord:** [discord.gg/CMVBmDQ5Fj](https://discord.gg/CMVBmDQ5Fj)
- **X / Twitter:** [@OpenJarvisAI](https://x.com/OpenJarvisAI)
- **Docs:** [open-jarvis.github.io/OpenJarvis](https://open-jarvis.github.io/OpenJarvis/)

## Contributing

We welcome contributions! See the [Contributing Guide](CONTRIBUTING.md) for incentives, contribution types, and the PR process.

Quick start for contributors:

```bash
git clone https://github.com/open-jarvis/OpenJarvis.git
cd OpenJarvis
uv sync --extra dev
uv run pre-commit install
uv run pytest tests/ -v
```

Browse the [Roadmap](https://open-jarvis.github.io/OpenJarvis/development/roadmap/) for areas where help is needed. Comment **"take"** on any issue to get auto-assigned.

## About

OpenJarvis is part of [Intelligence Per Watt](https://www.intelligence-per-watt.ai/), a research initiative studying the intelligence efficiency of AI systems. The project is developed at [Hazy Research](https://hazyresearch.stanford.edu/) and the [Scaling Intelligence Lab](https://scalingintelligence.stanford.edu/) at [Stanford SAIL](https://ai.stanford.edu/).

## Sponsors

<p>
  <a href="https://www.laude.org/">Laude Institute</a> &bull;
  <a href="https://datascience.stanford.edu/marlowe">Stanford Marlowe</a> &bull;
  <a href="https://cloud.google.com/">Google Cloud Platform</a> &bull;
  <a href="https://lambda.ai/">Lambda Labs</a> &bull;
  <a href="https://ollama.com/">Ollama</a> &bull;
  <a href="https://research.ibm.com/">IBM Research</a> &bull;
  <a href="https://hai.stanford.edu/">Stanford HAI</a>
</p>

## Citation
```bibtex
@misc{saadfalcon2026openjarvispersonalaipersonal,
      title={OpenJarvis: Personal AI, On Personal Devices}, 
      author={Jon Saad-Falcon and Avanika Narayan and Robby Manihani and Tanvir Bhathal and Herumb Shandilya and Hakki Orhun Akengin and Gabriel Bo and Andrew Park and Matthew Hart and Caia Costello and Chuan Li and Christopher Ré and Azalia Mirhoseini},
      year={2026},
      eprint={2605.17172},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2605.17172}, 
}
```

## License

[Apache 2.0](LICENSE)
