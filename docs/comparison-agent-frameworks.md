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

## Summary

| Choose... | If you need... |
|---|---|
| **OpenClaw** | The most channels, providers, companion apps, and a production-grade plugin ecosystem |
| **Hermes Agent** | Self-improving agents, persistent memory, smart routing, and a large community |
| **OmniClaw** | Container-isolated multi-agent orchestration with an ops dashboard and simple deployment |
