<div align="center">

<img src="https://raw.githubusercontent.com/HologramAgent/.github/main/profile/assets/logo.svg" width="76" alt="HologramAgent" />

# HologramAgent

**A resident single-session agent kernel and plugin ecosystem** —— self-hosted, process-isolated plugins, relevance-driven context

[Website](https://jianfeeeee.github.io/HologramAgent/) · [Kernel](https://github.com/JianFeeeee/HologramAgent) · [SDK Docs](https://jianfeeeee.github.io/hologramagentsdk/) · [SDK Repo](https://github.com/JianFeeeee/hologramagentsdk) · [All Plugins](https://github.com/HologramAgent?tab=repositories)

<sub>[中文](https://github.com/HologramAgent/.github/blob/main/profile/README.md) · **English**</sub>

</div>

---

HologramAgent is a resident agent kernel (`homed`) that runs on your own machine. LLM orchestration, memory, retrieval, context management and security live in the kernel; HTTP, files, devices and messaging channels attach as separate plugin processes. Plugins talk to the kernel over stdio RPC, shared memory and an event ring, and the kernel restarts crashed plugins with backoff.

What sets it apart from typical agent frameworks is context handling: instead of truncating on overflow or asking the model to summarize, it scores history by relevance and sinks low-scoring events into cold context, then distills them into a graph. Two other differences: startup order is resolved at build time, and plugins start as soon as their facilities are ready.

## Three layers

```text
Client layer    WebUI · waiter CLI · desktop GUI · remote device bridge (WebSocket) · QQ / A2A / ACP
                  ↓  channels · input ownership · remote sessions
Plugin layer    external plugin repos (separate processes, one repo each) + 12 built-in plugins
                  ↓  stdio RPC · shared memory · event ring · 9 stage hooks
Kernel layer    homed: 19 modules / 9 layers, ordered at build time, same-layer startup in parallel
                  agent types & virtual views · L1/L2/L3 memory · graph memory
                  knowledge / multimodal retrieval · parallel tools · skill · security · sudo
```

## Core repositories

| Repository | Layer | What it is |
|---|---|---|
| [HologramAgent](https://github.com/JianFeeeee/HologramAgent) | Kernel | Resident single-session agent kernel: multiple agent types, per-agentID virtual device/tool/skill views, three-layer memory, isolated plugin processes, security gates, sudo authorization, WebUI/CLI |
| [hologramagentsdk](https://github.com/JianFeeeee/hologramagentsdk) | SDK | Go plugin SDK: tools, stage hooks, channels, devices, sudo, skills, config warnings, plus the [plugin docs site](https://jianfeeeee.github.io/hologramagentsdk/) |
| [HologramAgent org](https://github.com/HologramAgent?tab=repositories) | Plugins | External plugin repos: protocols, devices & tools, productivity, dev & ops. Install as many as you need. |

## Kernel capabilities

| Area | Details |
|---|---|
| Context & memory | L1 context → L2 cold context → L3 graph memory; relevance-driven eviction; `coldcontext_query` restores full events on demand instead of hard-partial injection |
| Agent types & virtual views | `main` / `resident` / `rtchild` / `worker` / `safemode`; tools, plugins, skills and channels are scoped per `agentID` |
| Plugin system | Separate processes + stdio RPC / shared memory / event ring; 9 stage hooks; hot-plug and crash restart |
| Skills & knowledge | Progressive skill disclosure with per-instance visibility and write gates; knowledge search uses BM25 with dense fallback; graph memory and cold context remain private main-agent tools |
| Security & authorization | Declarative security profiles, secret firewall, pre-execution gates and sandbox; built-in sudo with `full` / `observe` / `auth` modes, per-instance stacks and audit |
| Multimodal | Image, audio and video blocks share one retrieval space with text (Chinese-CLIP + ONNX Runtime) |
| Clients | WebUI, waiter CLI, desktop GUI, remote device bridge; chat input is gated by the owner of the input channel (webui/cli), other instances are read-only |

## External plugins

| Category | Plugins |
|---|---|
| Protocols & access | [a2a](https://github.com/HologramAgent/a2a) · [acp](https://github.com/HologramAgent/acp) · [mcp](https://github.com/HologramAgent/mcp) · [clawhubadapter*](https://github.com/JianFeeeee/clawhubadapter) |
| Tools & devices | [browser](https://github.com/HologramAgent/browser) · [files](https://github.com/HologramAgent/files) · [cmd](https://github.com/HologramAgent/cmd) · [localuse](https://github.com/HologramAgent/localuse) · [ocr](https://github.com/HologramAgent/ocr) · [deepsearch](https://github.com/HologramAgent/deepsearch) · [weather](https://github.com/HologramAgent/weather) · [music](https://github.com/HologramAgent/music) · [bili](https://github.com/HologramAgent/bili) · [bilibili](https://github.com/HologramAgent/bilibili) · [ai_image](https://github.com/HologramAgent/ai_image) · [editdoc](https://github.com/HologramAgent/editdoc) |
| Productivity & life | [memo](https://github.com/HologramAgent/memo) · [calendar](https://github.com/HologramAgent/calendar) · [vikunja](https://github.com/HologramAgent/vikunja) · [rss](https://github.com/HologramAgent/rss) · [vanblog](https://github.com/HologramAgent/vanblog) · [timer*](https://github.com/JianFeeeee/hologramagent-timer) |
| Dev & ops | [commondev](https://github.com/HologramAgent/commondev) · [plugindev](https://github.com/HologramAgent/plugindev) · [recoverydiag](https://github.com/HologramAgent/recoverydiag) · [sanitizer](https://github.com/HologramAgent/sanitizer) · [luademo](https://github.com/HologramAgent/luademo) |

<sub>* `clawhubadapter` and `timer` source repos are still under the personal account and will move to the organization (old URLs redirect); `timer` will be renamed to `HologramAgent/timer`.</sub>

## Where to start

| Goal | Start here |
|---|---|
| Understand kernel design | [Architecture](https://github.com/JianFeeeee/HologramAgent/blob/main/ARCHITECTURE.md) · [Website](https://jianfeeeee.github.io/HologramAgent/) |
| Deploy on your machine | [README](https://github.com/JianFeeeee/HologramAgent/blob/main/README.md) · [Releases](https://github.com/JianFeeeee/HologramAgent/releases) |
| Write a plugin | [Plugin SDK docs](https://jianfeeeee.github.io/hologramagentsdk/) · [SDK repo](https://github.com/JianFeeeee/hologramagentsdk) |
| Let the agent build plugins | [plugindev](https://github.com/HologramAgent/plugindev) |
| Find ready-made capability | [All plugins](https://github.com/HologramAgent?tab=repositories) |

---

<div align="center">
<sub>Kernel <a href="https://github.com/JianFeeeee/HologramAgent/blob/main/LICENSE">AGPL-3.0-only</a> · SDK <a href="https://github.com/JianFeeeee/hologramagentsdk/blob/main/LICENSE">MIT</a> · Plugins under their own LICENSE</sub>
</div>
