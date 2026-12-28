<div align="center">

<img src="https://raw.githubusercontent.com/HologramAgent/.github/main/profile/assets/logo.svg" width="76" alt="HologramAgent" />

# HologramAgent

**常驻单 session Agent 内核与插件生态** —— 自托管、插件进程隔离、按相关度管理上下文

[介绍站](https://jianfeeeee.github.io/HologramAgent/) · [内核仓库](https://github.com/JianFeeeee/HologramAgent) · [SDK 文档](https://jianfeeeee.github.io/hologramagentsdk/) · [SDK 仓库](https://github.com/JianFeeeee/hologramagentsdk) · [全部插件](https://github.com/HologramAgent?tab=repositories)

<sub>**中文** · [English](https://github.com/HologramAgent/.github/blob/main/profile/README.en.md)</sub>

</div>

---

HologramAgent 是一个跑在自己机器上的常驻 Agent 内核（`homed`）。LLM 编排、记忆、检索、上下文与安全在核心里完成；HTTP、文件、设备、消息通道等能力全部由独立进程插件接入。插件通过 stdio RPC、共享内存和事件环与内核通信，崩溃后由内核退避重启。

它和常见 Agent 框架的主要差异在上下文管理：不是超窗就截断或让模型摘要，而是按相关度取舍，低分事件下沉成冷上下文，再蒸馏进图数据库。另外两处不同是启动顺序在编译期定序，以及插件按设施就绪提前启动。

## 三层结构

```text
客户端层   WebUI · waiter CLI · 桌面 GUI · 远程设备桥(WebSocket) · QQ / A2A / ACP
              ↓  通道 · 输入归属 · 远程会话
插件层     外部插件仓（独立进程，一插件一仓） + 12 个内置插件
              ↓  stdio RPC · 共享内存 · 事件环 · 9 个阶段钩子
内核层     homed：19 个模块 / 9 层，编译期定序、同层并行启动
            Agent 类型与虚拟面 · 三层记忆与冷上下文 · 图记忆
            知识库 / 多模态检索 · 工具并行 · skill · 安全 · sudo
```

## 核心仓库

| 仓库 | 层 | 是什么 |
|---|---|---|
| [HologramAgent](https://github.com/JianFeeeee/HologramAgent) | 内核 | 常驻单 session Agent 内核：多 agent 类型、按 agentID 分层的虚拟设备/工具/skill 面、三层记忆、插件进程隔离、安全闸门、sudo 授权、WebUI/CLI |
| [hologramagentsdk](https://github.com/JianFeeeee/hologramagentsdk) | SDK | Go 插件 SDK：工具、阶段钩子、通道、设备、sudo、skill、配置警告，以及 [插件文档站](https://jianfeeeee.github.io/hologramagentsdk/) |
| [HologramAgent 组织](https://github.com/HologramAgent?tab=repositories) | 插件 | 外部插件仓：协议接入、设备与工具、效率生活、开发运维，装多少就多出多少工具 |

## 内核能力

| 能力 | 说明 |
|---|---|
| 上下文与记忆 | L1 上下文 → L2 冷上下文 → L3 图记忆；按相关度取舍，`coldcontext_query` 按需回填完整事件，不部分硬灌 |
| Agent 类型与虚拟面 | `main` / `resident` / `rtchild` / `worker` / `safemode`；工具、插件、skill、通道按 `agentID` 分层授权 |
| 插件体系 | 独立进程 + stdio RPC / 共享内存 / 事件环；9 个阶段钩子；热插拔与崩溃自动重启 |
| 技能与知识 | skill 渐进披露，按实例裁剪可见性与写门禁；知识库 BM25 + 稠密兜底；图记忆与冷上下文是主 agent 私有工具族 |
| 安全与授权 | 声明式安全档位、密钥防火墙、执行前闸门与沙箱；内核 sudo 三档（`full` / `observe` / `auth`）、每实例私有栈与审计 |
| 多模态 | 图片/音频/视频块与文本共享检索空间（Chinese-CLIP + ONNX Runtime） |
| 客户端 | WebUI、waiter CLI、桌面 GUI、远程设备桥；聊天按输入通道 owner（webui/cli）做输入门控，其余实例只读 |

## 外部插件

| 分类 | 插件 |
|---|---|
| 协议与接入 | [a2a](https://github.com/HologramAgent/a2a) · [acp](https://github.com/HologramAgent/acp) · [mcp](https://github.com/HologramAgent/mcp) · [clawhubadapter*](https://github.com/JianFeeeee/clawhubadapter) |
| 工具与设备 | [browser](https://github.com/HologramAgent/browser) · [files](https://github.com/HologramAgent/files) · [cmd](https://github.com/HologramAgent/cmd) · [localuse](https://github.com/HologramAgent/localuse) · [ocr](https://github.com/HologramAgent/ocr) · [deepsearch](https://github.com/HologramAgent/deepsearch) · [weather](https://github.com/HologramAgent/weather) · [music](https://github.com/HologramAgent/music) · [bili](https://github.com/HologramAgent/bili) · [bilibili](https://github.com/HologramAgent/bilibili) · [ai_image](https://github.com/HologramAgent/ai_image) · [editdoc](https://github.com/HologramAgent/editdoc) |
| 效率与生活 | [memo](https://github.com/HologramAgent/memo) · [calendar](https://github.com/HologramAgent/calendar) · [vikunja](https://github.com/HologramAgent/vikunja) · [rss](https://github.com/HologramAgent/rss) · [vanblog](https://github.com/HologramAgent/vanblog) · [timer*](https://github.com/JianFeeeee/hologramagent-timer) |
| 开发与运维 | [commondev](https://github.com/HologramAgent/commondev) · [plugindev](https://github.com/HologramAgent/plugindev) · [recoverydiag](https://github.com/HologramAgent/recoverydiag) · [sanitizer](https://github.com/HologramAgent/sanitizer) · [luademo](https://github.com/HologramAgent/luademo) |

<sub>* `clawhubadapter` 与 `timer` 源码仓暂在个人账号下，待迁入组织后切换为组织链接（旧链接自动重定向）；`timer` 计划迁入并改名为 `HologramAgent/timer`。</sub>

## 从哪开始

| 你的目标 | 从这进入 |
|---|---|
| 了解内核设计与机制 | [架构文档](https://github.com/JianFeeeee/HologramAgent/blob/main/ARCHITECTURE.md) · [介绍站](https://jianfeeeee.github.io/HologramAgent/) |
| 在自己机器上部署 | [README](https://github.com/JianFeeeee/HologramAgent/blob/main/README.md) · [Releases](https://github.com/JianFeeeee/HologramAgent/releases) |
| 写一个插件 | [插件 SDK 文档](https://jianfeeeee.github.io/hologramagentsdk/) · [SDK 仓库](https://github.com/JianFeeeee/hologramagentsdk) |
| 让 Agent 自己写插件 | [plugindev](https://github.com/HologramAgent/plugindev) |
| 找现成能力 | [全部插件](https://github.com/HologramAgent?tab=repositories) |

---

<div align="center">
<sub>内核 <a href="https://github.com/JianFeeeee/HologramAgent/blob/main/LICENSE">AGPL-3.0-only</a> · SDK <a href="https://github.com/JianFeeeee/hologramagentsdk/blob/main/LICENSE">MIT</a> · 各插件仓许可见其 LICENSE</sub>
</div>
