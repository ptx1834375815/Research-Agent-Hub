# Research-Agent-Hub


![Overview Architecture](assets/overview.png)

**English** | [中文](#中文说明) | [Architecture 详细架构](docs/ARCHITECTURE.md) | [Case Study 脱敏案例](examples/case_study_generic_slope/README.md)

> **Layered Multi-Agent Research Orchestrator: From Raw Ideas & Simulations to Publication-Ready Manuscripts**

Unlike simple single-agent wrappers, **Research-Agent-Hub** is a **4-layer multi-model research production system** proven across 20+ real scientific projects. It separates *Chief Editor reasoning*, *Literature verification*, *24/7 Numerical batching*, *Publication-grade figure polishing*, and *Blind cross-review* into dedicated agent roles coordinated via `tmux`, `aoe`, declarative `GOAL`/Skills templates, and Feishu remote control.

### 4-Layer Division of Labor
- **L1 Coordinator & Chief Editor (Gemini / Claude)**: Research framing, logic architecture, low-token final rewriting, final sign-off.
- **L2 Specialized Workers**:
  - *Literature Agent* (DeepSeek + Crossref): Verifies real DOIs; zero hallucination.
  - *Compute & Audit Agent* (DeepSeek V4 Pro API): 24/7 simulations, clean-room reproduction, single-source-of-truth number tables.
  - *Figure Polish Agent* (Kimi For Coding): Visual self-inspection, fixing overlaps, publication layouts.
  - *Blind Reviewer Agent* (GLM-5.3): Read-only cross-review, contradiction tables, red-line compliance.
- **L3 Skills & Templates (`templates/`)**: `GOAL_01_逻辑预处理模板.md`, `GOAL_02_重写原料包模板.md`, LaTeX→DOCX double-spaced pipeline.
- **L4 Infra & Watchdog (`scripts/`)**: `hub-aoe-worker`, `hub-worker-notify`, `hub-leader-failover`, `hub-feishu-inbox`, `hub-patrol-lite`.

👉 Read the full [Architecture Guide](docs/ARCHITECTURE.md) and the [End-to-End Anonymized Case Study](examples/case_study_generic_slope/README.md).

---

## 中文说明

> **分层多 Agent 科研生产中枢：从文献、计算、多轮盲审到可发表标准手稿的全链路闭环**

这不是一个简单的“套壳脚本集”，而是一套在 20+ 真实科研项目中打磨出来的**四层多模型科研协同框架**：把“谁查文献、谁跑计算、谁画图自查、谁抓逻辑矛盾、谁重写终稿、谁做脱敏验收”彻底拆解为标准化分工，配合 `tmux + aoe + 飞书遥控 + 自动故障接管`，实现 24 小时低成本高质量科研产出。

### 核心阅读入口
1. **[四层架构、角色分工、Skills 调用与 6 阶段发表闭环](docs/ARCHITECTURE.md)**
2. **[标准任务模板库（5 模块逻辑预处理 / 重写原料包）](templates/)**
3. **[100% 脱敏端到端实战案例（如何抓出 3 处逻辑硬伤并打磨至可发表标准）](examples/case_study_generic_slope/README.md)**
4. **[核心调度与看门狗脚本](scripts/)**

---

## License & Commercial Use / 协议与商业授权

- **Open Source (AGPL-3.0)**: Free for academic, personal, and open-source use under **GNU AGPL v3.0**. Any modified version or network service deployment must also be open-sourced under AGPL-3.0.
- **Commercial License**: For closed-source commercial use, private deployment, or consulting, please open a GitHub Issue to request a commercial license.
