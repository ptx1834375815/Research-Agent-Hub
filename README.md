# Research-Agent-Hub

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-142B44.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-1E4E79.svg)]()
[![Multi-Agent](https://img.shields.io/badge/Architecture-4--Layer_Multi--Agent-2F3E4E.svg)](docs/ARCHITECTURE.md)

**English** | [中文文档](#中文文档) | [Detailed Architecture](docs/ARCHITECTURE.md) | [Anonymized Case Study](examples/case_study_generic_slope/README.md)

![Overview Architecture](assets/overview.png)

> **Stop burning 300k tokens in a single chat window. Run a 4-layer, 24/7 autonomous research team across Gemini, Claude, DeepSeek, GLM, and Kimi—controlled directly from Feishu.**

### Why Research-Agent-Hub? (Before vs After)

| Pain Point | Traditional Single-Agent Chat | Research-Agent-Hub (4-Layer OS) |
|---|---|---|
| **Context Bloat** | 200k–350k tokens snowballed in one window; old errors pollute new drafts | **≤2500-word structured brief** handoff; cuts chief-editor token cost by **~70%** |
| **5-Hour Quota Walls** | Workflow dies overnight when one provider hits rate limits | **Auto-Failover (`hub-leader-failover`)** switches standby models seamlessly |
| **Hallucinated Citations** | Model invents DOIs or mixes conflicting numbers across sections | Dedicated **Literature Agent (Crossref)** + **Single-Source-of-Truth Number Table** |
| **Manual Babysitting** | Constantly polling terminals to see if jobs finished | **Zero-token `hub-worker-notify`** wakes coordinator only on completion |

### Repository Structure
```text
Research-Agent-Hub/
├── docs/ARCHITECTURE.md                 # 4-layer design, Skills protocol & 6-stage review loop
├── templates/                           # Declarative GOAL templates (5-module audit & rewrite brief)
├── examples/case_study_generic_slope/   # 100% anonymized end-to-end manuscript polishing case
├── scripts/                             # hub-aoe-worker, hub-leader-failover, hub-feishu-inbox, etc.
└── .env.example                         # Environment variable template (zero secrets committed)
```

### Quick Start
```bash
git clone https://github.com/ptx1834375815/Research-Agent-Hub.git
cd Research-Agent-Hub
cp .env.example .env   # Configure local workspace path & Feishu webhook (NEVER commit .env)
```

---

## 中文文档

> **别再在一个对话框里滚雪球烧 30 万 Token。用四层多模型科研中枢，把 Gemini / Claude / DeepSeek / GLM / Kimi 编排成 24 小时自动协作的科研团队。**

### 核心解决什么问题？
1. **终结上下文膨胀与口径打架**：先由低成本国产模型按 [五模块预处理模板](templates/GOAL_01_逻辑预处理模板.md) 把几万字初稿压成 ≤2500 字《重写原料包》，再由总控大脑一次重写定稿，**单篇省 70% Token**，彻底消除前后自相矛盾。
2. **终结半夜撞 5 小时限额**：`hub-leader-failover` 实时监测主中枢状态，撞限额或断连自动切换备用模型无缝接管。
3. **手机飞书遥控 + 零 Token 自动回报**：出门在外发一条飞书消息即可派工；`hub-worker-notify` 监听所有 `aoe`/`tmux` 窗口，谁跑完自动唤醒中枢验收。
4. **完整脱敏实战案例**：详见 [缓坡管沟稳定性端到端案例](examples/case_study_generic_slope/README.md)，完整展示多 Agent 如何拦截物理符号 Bug、抓出 3 处逻辑硬伤并打磨至可发表标准。

---

## Ecosystem / 配套开源生态

| Repository | Role | Positioning |
|---|---|---|
| **[Research-Agent-Hub](https://github.com/ptx1834375815/Research-Agent-Hub)** | Multi-Agent Research OS | 4-layer LLM orchestrator (`tmux` + `aoe` + Feishu + Failover) |
| **[Voice-LifeCoach](https://github.com/ptx1834375815/Voice-LifeCoach)** | Digital Secretary (数字秘书) | 24/7 voice capture → personal `History` → 30-min proactive coaching |
| **[Geo-Academic-Toolbox](https://github.com/ptx1834375815/Geo-Academic-Toolbox)** | Publishing Pipeline | Single-source `LaTeX/Markdown → Double-Spaced DOCX & PDF` |

## License & Commercial Use / 开源协议与商业授权

- **Open Source (`AGPL-3.0-only`)**: Free for academic, personal, and open-source use. Any modified version or network service deployment must also be open-sourced under AGPL-3.0.
- **Commercial License**: For closed-source commercial use, private deployment, or enterprise consulting, please open a GitHub Issue to request a commercial license.
