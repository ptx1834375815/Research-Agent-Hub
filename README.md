# Research-Agent-Hub

**English** | [中文](#中文说明)

> **Multi-Model, 24/7 Autonomous Research Orchestrator (`tmux` + `aoe` + Feishu + Auto-Failover)**

A battle-tested multi-agent orchestration framework built for running 20+ concurrent research and engineering workspaces with zero-token background monitoring, automatic quota failover across LLMs (Gemini / Claude / DeepSeek / GLM / Kimi), and mobile control via Feishu.

### Key Features
- **Zero-Token Patrol & Auto-Notify**: `hub-worker-notify` and `hub-patrol-lite` monitor all agent sessions and wake the coordinator only when a worker finishes.
- **Automatic Multi-Model Failover**: `hub-leader-failover` seamlessly switches to a standby coordinator when the primary hits 5-hour quota limits or disconnects.
- **Feishu Remote Control**: Dispatch tasks from your phone and receive 30-minute status briefs.
- **Low-Token Manuscript Pipeline**: Compress long drafts into structured ≤2500-word briefs with budget models before final rewriting.

### Quick Start
```bash
cp .env.example .env
# Fill in your local paths and Feishu credentials (NEVER commit .env)
```

---

## 中文说明

> **多模型 24 小时科研自动化中枢框架（`tmux` + `aoe` + 飞书遥控 + 自动故障接管）**

一套在 20+ 真实科研与工程项目并行实战中打磨出来的**多 Agent 科研中枢开源框架**：用手机飞书远程指挥多个大模型（Gemini / Claude / DeepSeek / GLM / Kimi），自动监控任务完成、自动切换限额模型、自动生成巡检看板。

### 核心亮点
- **零 Token 巡检与自动回报**：`hub-worker-notify` + `hub-patrol-lite` 实时监控全部 Agent 会话，谁跑完自动唤醒中枢验收。
- **多模型故障自动接管（Failover）**：主中枢撞 5h 限额或断连时，`hub-leader-failover` 自动唤醒备用中枢无缝接管。
- **飞书双向遥控**：手机发消息即可给终端 Agent 派活并收半小时简报。
- **省 Token 论文重构范式**：先用国产模型将长文压成 ≤2500 字《重写原料包》，再由主力模型一次定稿，省 70% 上下文。

---

## License & Commercial Use / 协议与商业授权

- **Open Source (AGPL-3.0)**: Free for academic, personal, and open-source use under **GNU AGPL v3.0**. Any modified version or network service deployment must also be open-sourced under AGPL-3.0.
- **Commercial License**: If your company/organization wishes to use this project in a **closed-source / proprietary** product or requires **custom deployment & consulting**, please open a GitHub Issue or contact the author for a commercial license.
- **开源协议（AGPL-3.0）**：个人学习、科研及开源项目可免费使用；任何修改、二次分发或作为网络服务部署，均须同样按 AGPL-3.0 开源。
- **商业闭源授权**：企业或机构如需**闭源商用、私有化部署或定制开发**，请通过 GitHub Issue 或作者主页联系获取商业授权。
