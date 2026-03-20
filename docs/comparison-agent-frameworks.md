# OpenClaw vs Hermes Agent vs OmniClaw: Comparison

## Overview

| | **OpenClaw** | **Hermes Agent** | **OmniClaw** |
|---|---|---|---|
| **Focus** | Multi-channel AI gateway with plugin architecture | Self-improving AI agent with skill learning | Multi-agent orchestration with container isolation |
| **Language** | TypeScript (ESM) | Python 3.11+ | TypeScript (Bun) |
| **License** | MIT | MIT | MIT |
| **Stars** | N/A (private/org) | ~9,400+ | ~11 |
| **Maturity** | Production (v2026.3.14, calendar versioning) | Active dev (v0.4.0-dev) | Early stage (537 commits) |

---

## Architecture

### OpenClaw
A **local-first gateway** with a WebSocket control plane (`ws://127.0.0.1:18789`). Incoming messages from 25+ channels route through a unified session layer to the Pi agent runtime (runs in an isolated child process via JSON-RPC). Plugin architecture for both channels and LLM providers. Companion apps for macOS (menu bar), iOS, and Android.

### Hermes Agent
A **monolithic agent process** with a modular Python backend (`agent/` — 17 modules). Core loop: prompt builder → smart model router → context compressor → tool executor → skill distiller. The agent learns reusable "skills" after completing complex tasks and self-improves them. Gateway subprocess manages multi-channel delivery.

### OmniClaw
A **single-process orchestrator** built on Bun that spawns agents into isolated containers (Apple Container on macOS, Docker on Linux). File-based IPC between orchestrator and agents. Web ops dashboard with topology graphs and live logs via Datastar SSE. Peer discovery allows OmniClaw-to-OmniClaw collaboration.

---

## Messaging Channels

| Channel | **OpenClaw** | **Hermes Agent** | **OmniClaw** |
|---|---|---|---|
| WhatsApp | Yes (Baileys) | Yes | Yes (Baileys) |
| Telegram | Yes (grammY) | Yes | Yes (grammY) |
| Discord | Yes (discord.js) | Yes | Yes (discord.js) |
| Slack | Yes (Bolt) | Yes | Yes (Bolt) |
| Signal | Yes (signal-cli) | Yes | No |
| iMessage | Yes (legacy + BlueBubbles) | No | No |
| Matrix | Yes (plugin) | No | No |
| MS Teams | Yes (plugin) | No | No |
| IRC | Yes | No | No |
| LINE, Feishu, Nostr, etc. | Yes (20+ plugin channels) | No | No |
| Home Assistant | No | Yes | No |

**Winner: OpenClaw** — 25+ channels via plugin architecture vs 6 (Hermes) or 4 (OmniClaw).

---

## LLM Provider Support

| Provider | **OpenClaw** | **Hermes Agent** | **OmniClaw** |
|---|---|---|---|
| Anthropic (Claude) | Yes | Yes | Yes (primary) |
| OpenAI | Yes | Yes | No |
| Google (Gemini) | Yes | No | No |
| Ollama (local) | Yes | No | No |
| OpenRouter | Yes | Yes (200+ models) | No |
| Bedrock, Mistral, XAI, etc. | Yes (40+ providers) | Partial | No |
| Custom OpenAI-compatible | Yes | Yes | No |

**Winner: OpenClaw** — 40+ provider plugins. Hermes is strong with OpenRouter. OmniClaw is Claude-centric.

---

## Agent Capabilities

| Feature | **OpenClaw** | **Hermes Agent** | **OmniClaw** |
|---|---|---|---|
| **Multi-agent** | Yes (workspace isolation, session routing) | Yes (subagent spawning) | Yes (per-agent containers, cross-agent messaging) |
| **Self-improving skills** | No | Yes (core differentiator) | No |
| **Persistent memory** | Session-based | Yes (Honcho dialectic user modeling, FTS5 search) | SQLite persistence |
| **Tool count** | First-class tools (browser, canvas, cron, nodes) | 40+ built-in tools | Container-isolated tool execution |
| **Browser automation** | Yes (Playwright) | Yes | No (delegated to agent in container) |
| **Scheduled tasks (cron)** | Yes | Yes (with cross-platform delivery) | Yes (cron, interval, one-shot) |
| **Voice** | Yes (wake + talk mode, ElevenLabs, system TTS) | Yes (TTS, transcription) | No |
| **Canvas/visual workspace** | Yes (A2UI framework) | No | Web ops UI (topology, logs, tasks) |
| **Container isolation** | Docker support | Docker, SSH, Modal, Daytona, Singularity | Apple Container / Docker (core design) |
| **MCP support** | Yes | Yes | No |
| **Companion mobile apps** | Yes (iOS, Android) | No | No |
| **Migration from OpenClaw** | N/A | Yes (`hermes claw migrate`) | No |

---

## Deployment

| | **OpenClaw** | **Hermes Agent** | **OmniClaw** |
|---|---|---|---|
| **Install** | `npm i -g openclaw` + guided onboard | Single bash script | Bun install + container setup |
| **Daemon** | LaunchD (macOS) / systemd (Linux) | Manual / Docker | Single Bun process |
| **Min hardware** | Any Node 22+ host | $5 VPS | macOS or Linux with Bun 1.3+ |
| **Execution backends** | Local, Docker | Local, Docker, SSH, Daytona, Singularity, Modal | Apple Container, Docker |
| **Remote access** | Tailscale Serve/Funnel, SSH tunnels | Built-in | Peer discovery (OmniClaw-to-OmniClaw) |
| **Web UI** | Yes (gateway dashboard) | CLI/TUI | Yes (Datastar ops dashboard) |

---

## Security

| | **OpenClaw** | **Hermes Agent** | **OmniClaw** |
|---|---|---|---|
| **DM pairing** | Yes (pairing codes for unknown senders) | No | No |
| **Allowlists** | Per-channel sender allowlists | No | No |
| **Data redaction** | No | Yes (`redact.py`) | No |
| **Container isolation** | Optional Docker | Multiple backends | Core design (read-only mounts, explicit writable paths) |
| **Peer auth** | N/A | N/A | Signed peer authentication |
| **Layered context** | CLAUDE.md at repo level | N/A | CLAUDE.md at server/category/channel/agent scopes |

---

## Key Differentiators

### OpenClaw
- **Broadest channel coverage** (25+ platforms) with a mature plugin SDK
- **40+ LLM provider integrations** — true provider-agnostic
- **Companion apps** for macOS, iOS, Android with device-local actions
- **Live Canvas** (A2UI) for agent-driven visual workspaces
- **Production-grade** with calendar versioning, V8 coverage thresholds, pre-commit gates

### Hermes Agent
- **Self-improving skill system** — autonomously learns and refines reusable procedures (unique feature)
- **Persistent memory** with dialectic user modeling and full-text search
- **Smart model routing** — auto-selects the optimal model per task
- **RL training integration** (Atropos environments) for training next-gen tool-calling models
- **6 execution backends** including serverless GPU (Modal) and HPC (Singularity)
- **Largest community** (~9,400 stars)

### OmniClaw
- **Container-first isolation** — agents run in sandboxed containers by default
- **Web ops dashboard** with topology visualization and live streaming logs
- **Peer discovery** for multi-machine agent networks
- **Layered context scoping** (server → category → channel → agent)
- **Simplest architecture** — single Bun process, file-based IPC, no distributed infrastructure

---

## Deep Dive: Hermes Agent vs OpenClaw

### Agent Runtime Pipeline

**OpenClaw** uses a multi-process architecture. The core entry point is `runEmbeddedPiAgent()` (`src/agents/pi-embedded-runner/run.ts`, ~1700 LOC) which enqueues work into per-session and global lanes, resolves workspace directories, loads runtime plugins, and enters an attempt loop. The actual LLM call happens in `runEmbeddedAttempt()` (`src/agents/pi-embedded-runner/run/attempt.ts`, ~2900 LOC), which creates an `AgentSession`, assembles tools, builds the system prompt via `buildAgentSystemPrompt()` (`src/agents/system-prompt.ts`), and streams via `@mariozechner/pi-ai`. The run loop supports up to 160 retry iterations with per-auth-profile rotation, overload backoff (250ms-1500ms), and automatic context compaction on overflow.

**Hermes Agent** uses a single-process ReAct loop in `AIAgent.run_conversation()` (`run_agent.py`, ~1800 LOC):

1. Build messages -- system prompt (SOUL.md + MEMORY.md snapshot + USER.md snapshot + skills index + AGENTS.md + tool defs)
2. Check compression -- if tokens exceed threshold (default 50% of context window), summarize middle messages via a cheap model (e.g. Gemini Flash)
3. Call LLM -- `chat.completions.create()` (OpenAI-compatible) or Anthropic native `messages.create()`
4. Dispatch tools -- concurrent execution via `ThreadPoolExecutor` (except sequential-only tools like `clarify`)
5. Loop until text response or iteration budget exhausted (default 90)

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Process model** | Multi-process (gateway + agent child via JSON-RPC) | Single process, multi-threaded tool dispatch |
| **Retry budget** | Up to 160 iterations with auth rotation | 90 iterations with shared parent/child budget |
| **Context assembly** | Dynamic sections (identity, skills, memory, senders, voice, docs, sandbox) via `buildAgentSystemPrompt()` | Layered prompt builder (SOUL.md, MEMORY.md, USER.md, skills, AGENTS.md, tools) |
| **Prompt caching** | Provider-level (Anthropic cache headers) | Explicit `prompt_caching.py` module; invalidated on compression |
| **Streaming** | `streamSimple()` + OpenAI WebSocket + Ollama custom | OpenAI-compatible streaming; Anthropic native |
| **Entry points** | Gateway WebSocket, CLI, mobile apps, web UI | CLI, gateway subprocess, ACP adapter (IDE), cron scheduler |

### Context and Compression

**OpenClaw** uses a pluggable `ContextEngine` interface (`src/context-engine/types.ts`) with lifecycle hooks: `bootstrap`, `ingest`, `ingestBatch`, `afterTurn`, `assemble`, `compact`. Context engines are registered in a process-global registry and resolved via plugin configuration. Compaction (`src/agents/compaction.ts`) performs chunked summarization with configurable identifier preservation policies (strict/custom/off) and a 20% safety margin for token estimation.

**Hermes Agent** compresses when tokens hit a configurable threshold (50-85% of context window). The compression summarizer is a separate cheap LLM call. Session lineage is preserved across compression splits. Configuration is simpler but less extensible:

```yaml
compression:
  enabled: true
  threshold: 0.50
  summary_model: "google/gemini-3-flash-preview"
```

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Engine abstraction** | Pluggable `ContextEngine` with 6 lifecycle hooks | Single hardcoded compressor |
| **Trigger** | Context overflow detection (automatic) | Token threshold (configurable 50-85%) |
| **Summarizer** | Same model (self-compact) | Separate cheap model (cost-optimized) |
| **Identifier preservation** | Yes (strict/custom/off policies) | Session lineage only |
| **Bootstrap context** | CLAUDE.md/AGENTS.md with budget analysis | SOUL.md + AGENTS.md (static injection) |

### Memory Architecture

**OpenClaw** memory is session-oriented: conversations persist as JSONL files under `~/.openclaw/agents/<agentId>/sessions/`. The `MemoryIndexManager` (`src/memory/manager.ts`) provides SQLite + `sqlite-vec` vector storage, BM25 full-text search, and hybrid MMR retrieval (`src/memory/mmr.ts`). Embedding providers include OpenAI, Gemini, Voyage, Mistral, Ollama, and local node-llama with auto-fallback and batch support. Temporal decay scoring (`src/memory/temporal-decay.ts`) deprioritizes stale memories. Agent-facing tools: `memory_search`, `memory_get`.

**Hermes Agent** has a five-layer memory architecture:

| Layer | Storage | Capacity | Purpose |
|---|---|---|---|
| **MEMORY.md** | `~/.hermes/memories/MEMORY.md` | 2,200 chars (~800 tokens) | Agent operational notes |
| **USER.md** | `~/.hermes/memories/USER.md` | 1,375 chars (~500 tokens) | User profile and preferences |
| **FTS5 session search** | SQLite (`~/.hermes/state.db`) | Unbounded | Temporal recall ("what did I do last Tuesday?") |
| **Honcho dialectic** | External API (vector + dialectic reasoning) | Unbounded | Cross-session user modeling via structured fact extraction |
| **Skill memory** | `~/.hermes/skills/**/*.md` | Unbounded | Procedural memory (reusable task patterns) |

Key differences:
- Hermes separates "what the agent knows" (MEMORY.md) from "what the agent knows about the user" (USER.md + Honcho). OpenClaw unifies these in a single vector store.
- Hermes FTS5 indexes LLM-summarized sessions (not raw transcripts), reducing noise. OpenClaw indexes with configurable embeddings for hybrid search.
- Hermes has no expiration/forgetting mechanism -- memories and skills accumulate indefinitely. OpenClaw has temporal decay scoring.
- Honcho dialectic modeling (agent queries "What does this user care about?" and gets a reasoned answer) has no OpenClaw equivalent -- it is Hermes's most unique memory feature.

### Self-Improving Skill System (Hermes-only)

This is Hermes Agent's core differentiator. OpenClaw has no equivalent.

**How it works:**
1. Agent completes a complex multi-step task (5+ steps)
2. Agent evaluates whether the task warrants skill creation (complexity + reuse potential)
3. Skill is distilled into a SKILL.md file with YAML frontmatter and progressive-disclosure sections (When to Use, Quick Reference, Procedure, Pitfalls, Verification)
4. Skills are stored in `~/.hermes/skills/<category>/<skill-name>/SKILL.md` with optional helper scripts
5. A vector store indexes all skills; on new tasks, closest matching skill is retrieved as a scaffold
6. Each time a skill runs, the agent checks whether steps can be improved and updates the file

**Self-evolution pipeline** (separate repo: `hermes-agent-self-evolution`):
- Uses DSPy + GEPA (Genetic-Pareto Prompt Evolution) to optimize skills, tool descriptions, and system prompt sections
- Reads execution traces to understand *why* things fail, proposes targeted mutations
- Safety gates: 100% pytest pass, size limits, semantic preservation, mandatory human PR review
- Cost: ~$2-10 per optimization cycle (API calls only, no GPU)

**Skills ecosystem:**
- 70+ bundled and optional skills across 15+ categories
- agentskills.io compatibility for cross-tool portability
- Install from: agentskills.io, GitHub repos, ClawHub, LobeHub, skills.sh
- Command: `hermes skills install <source>`

### Tool System

**OpenClaw tools** (`src/agents/openclaw-tools.ts`, `src/agents/tools/`):

| Category | Tools |
|---|---|
| File ops | `read`, `write`, `edit`, `apply_patch`, `grep`, `find`, `ls` |
| Execution | `exec` (PTY), `process` (background sessions) |
| Web | `web_search` (Brave API), `web_fetch` (readability + SSRF protection) |
| Browser | `browser` (Playwright) |
| Canvas | `canvas` (A2UI present/eval/snapshot) |
| Nodes | `nodes` (paired device: camera, screen, notifications) |
| Scheduling | `cron` (cron jobs, wake events, reminders) |
| Messaging | `message` (send, polls, reactions, inline buttons) |
| Infrastructure | `gateway` (restart, config, updates) |
| Multi-agent | `agents_list`, `sessions_list/history/send/spawn/yield`, `subagents` |
| Media | `image`, `image_generate`, `tts`, `pdf` |
| Memory | `memory_search`, `memory_get` |
| MCP | Dynamic tools from connected MCP servers |
| Plugin tools | Via `resolvePluginTools()` from 75 extensions |

Tool policy pipeline: sandbox policy → owner-only → group → subagent → message-provider → explicit allowlists (`src/agents/tool-policy-pipeline.ts`). Loop detection at `src/agents/tool-loop-detection.ts`.

**Hermes Agent tools** (self-registering via `tools/registry.py`):

| Category | Tools |
|---|---|
| Terminal | `terminal` (6 execution backends) |
| File ops | `read_file`, `write_file`, `patch_file`, `search_files` |
| Web | `web_search`, `web_extract` (Firecrawl API) |
| Browser | `browser_navigate/snapshot/vision/action` (Browserbase or local Playwright, CDP) |
| Vision | `vision_analyze` |
| Image gen | `image_generate` |
| TTS | Edge, ElevenLabs, OpenAI, NeuTTS engines |
| Code execution | `execute_code` (RPC sandbox, refunded iterations) |
| Memory | `memory_save` (MEMORY.md/USER.md management) |
| Session search | `session_search` (FTS5 recall) |
| Honcho | `honcho_context/search/conclude`, `query_user_context` |
| Planning | `todo` |
| Clarification | `clarify` (interactive, sequential-only) |
| Delegation | `delegate_task` (subagent, batch up to 3 parallel) |
| Skills | `skill_manage` (install/load/create) |
| Scheduling | `cronjob` (natural language, timezone-aware) |
| Messaging | `send_message` (outbound to any platform) |
| MOA | Mixture-of-agents reasoning |
| Home Assistant | `ha_*` tools |
| RL training | `rl_*` tools (Atropos) |
| MCP | Dynamic toolsets from MCP servers |

Tool security: Tirith pre-execution command scanning (v0.3.0+), env var stripping, Docker mount opt-in.

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Unique tools** | Canvas/A2UI, Nodes (paired devices), gateway control | Skills, Honcho, delegate_task, MOA, Home Assistant, RL training |
| **Tool registration** | Plugin SDK factories with context injection | Self-registering via import-time `registry.register()` |
| **Tool policy** | Multi-layer pipeline (6 policy stages) | Tirith command scanning + toolset enable/disable |
| **MCP** | Yes (stdio transport, bundle + user config) | Yes (stdio + HTTP, auto-reload on config change) |
| **Execution isolation** | Docker sandbox with SSH FS bridging | 6 backends (local, Docker, SSH, Daytona, Singularity, Modal) |

### LLM Provider Routing

**OpenClaw** supports 40+ providers via extension plugins (`src/agents/models-config.providers.ts`). Auth profiles (`src/agents/auth-profiles.ts`) support API keys, OAuth, and device-code flows with rotation and cooldown on failure. Model fallback (`src/agents/model-fallback.ts`) handles abort, timeout, rate-limit, billing, context overflow, and overload errors automatically. Streaming via `streamSimple()`, OpenAI WebSocket (`src/agents/openai-ws-stream.ts`), and Ollama custom (`src/agents/ollama-stream.ts`).

**Hermes Agent** supports 8+ providers with a 5-tier precedence: CLI args > env vars > `config.yaml` > `.env` > defaults. Two routing mechanisms:

1. **Centralized `/model` command** -- hot-swap providers mid-conversation; history, memory, and skills carry over
2. **Smart model routing** -- routes simple queries (under 160 chars / 28 words) to a cheaper model:
   ```yaml
   smart_model_routing:
     enabled: true
     max_simple_chars: 160
     max_simple_words: 28
     cheap_model:
       provider: openrouter
       model: google/gemini-2.5-flash
   ```
3. **Auxiliary model routing** -- specialized tasks (vision, web extraction, summarization) get independent provider/model config

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Provider count** | 40+ (plugin-based) | 8+ (config-based) |
| **Auth model** | Multi-profile with rotation + cooldown | Single credential per provider |
| **Smart routing** | No (user-configured model) | Yes (auto-routes simple queries to cheap model) |
| **Auxiliary models** | No (single model per session) | Yes (per-task model overrides for vision, summarization, etc.) |
| **Hot-swap** | Config change + restart | `/model` command, no restart |
| **Failover** | Automatic across allowlist with error classification | Manual provider switch |

### Multi-Agent Capabilities

**OpenClaw** provides multi-session orchestration via tools: `sessions_spawn`, `sessions_send`, `sessions_yield`, `sessions_list`, `sessions_history`, `subagents`, `agents_list`. Agents are isolated by workspace and session key (`agent:<agentId>:<sessionKey>`). Session write locks prevent conflicts.

**Hermes Agent** uses `delegate_task` (`tools/delegate_tool.py`):
- Fresh `AIAgent` instance per delegation
- Inherits parent's model, tools, configuration
- Depth limit: max 2 (parent → child → no further)
- Shared iteration budget via `IterationBudget` (default 90 across all)
- Batch mode: up to 3 parallel tasks
- Children cannot communicate with each other

Planned but not shipped (issue #344): LLM-based coordinator routing, agent pooling (up to 10 clones), DAG-based workflows, inter-agent cooperation.

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Model** | Session-routed agents with shared gateway | Parent-child delegation (max depth 2) |
| **Inter-agent comms** | Yes (via `sessions_send`) | No (children isolated) |
| **Concurrency** | Multiple concurrent sessions | Up to 3 parallel delegations |
| **Shared budget** | Per-session (independent) | Shared 90-iteration budget across parent+children |
| **Isolation** | Workspace + session key | Fresh instance per delegation |

### Security Comparison

**OpenClaw** security is multi-layered and production-hardened:
- Pairing codes (`src/pairing/pairing-store.ts`): 8-char codes, 1-hour TTL, max 3 pending
- Per-channel allowlists with caching
- DM policy enforcement per channel plugin
- Docker sandboxing with SSH FS bridging and configurable scope
- Tool policy pipeline (6 stages)
- Comprehensive security audit (`src/security/audit.ts`): config regex, dangerous tools, mutable allowlist detection, external content scanning, safe regex validation, temp path guards, Windows ACL checks
- Gateway auth with rate limiting and role-based policy
- HMAC-hashed owner IDs (SHA-256) in system prompt

**Hermes Agent** security is newer and less comprehensive:
- Tirith pre-execution command scanning (v0.3.0)
- Docker workspace mount as explicit opt-in
- Environment variable stripping from subprocesses
- PII redaction (`redact.py`) in gateway mode only
- No pairing codes, no allowlists, no multi-layer auth

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Sender verification** | Pairing codes + allowlists | None |
| **Command scanning** | Tool policy pipeline (6 stages) | Tirith pre-execution scanning |
| **Data protection** | HMAC-hashed owner IDs | PII redaction (gateway only) |
| **Audit tooling** | Comprehensive security audit module | None documented |
| **Gateway auth** | Rate-limited + role-based | None documented |
| **Container hardening** | Docker sandbox + SSH FS bridge | Docker opt-in + env stripping |

### Testing and Quality Gates

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Framework** | Vitest (V8 coverage) | pytest |
| **Test count** | ~2,585 test files | ~3,000 tests |
| **Coverage threshold** | 70% lines/functions/statements, 55% branches | None documented |
| **Lint/format** | Oxlint + Oxfmt, hard gate before commit | Not documented as hard gate |
| **Type checking** | TypeScript strict (tsgo) | Python (no strict typing documented) |
| **Pre-commit gates** | `pnpm check` must pass | Not documented |
| **CI** | Pre-commit hooks + CI pipeline | GitHub Actions |
| **Test profiles** | Standard, low-memory, live, Docker e2e, onboard e2e | Standard pytest run |

### Community and Ecosystem

| Aspect | OpenClaw | Hermes Agent |
|---|---|---|
| **Stars** | N/A (private/org) | ~4,500 |
| **Contributors** | Core team | 63+ (v0.2.0: 216 PRs; v0.3.0: 248 PRs in 5 days) |
| **Release cadence** | Calendar versioning, regular releases | Extremely fast (v0.2.0 → v0.3.0 in 5 days) |
| **Extensions** | 75 plugin packages | 70+ bundled skills + plugin dir |
| **Skills marketplace** | No | agentskills.io, ClawHub, LobeHub, skills.sh |
| **Companion apps** | macOS, iOS, Android | None (CLI/TUI only) |
| **IDE integration** | No | ACP adapter (VS Code, Zed, JetBrains) |
| **Migration path** | N/A | `hermes claw migrate` imports OpenClaw config |

---

## Summary

| Choose... | If you need... |
|---|---|
| **OpenClaw** | The most channels, providers, companion apps, and a production-grade plugin ecosystem |
| **Hermes Agent** | Self-improving agents, persistent memory, smart routing, and a large community |
| **OmniClaw** | Container-isolated multi-agent orchestration with an ops dashboard and simple deployment |
