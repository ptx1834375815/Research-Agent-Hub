# Multi-Agent Research Architecture / 多 Agent 科研协同分层架构

## 1. 四层架构总览（4-Layer Architecture）

```mermaid
flowchart TB
    U["用户 / PI（手机飞书 / 终端）"] --> L1
    subgraph L1["L1 总控大脑层（Coordinator & Chief Editor）"]
        C1["Gemini / Claude<br/>选题立意 · 逻辑架构 · 终稿重写 · 最终把关"]
    end
    L1 --> L2A & L2B & L2C & L2D
    subgraph L2["L2 专项执行层（Specialized Worker Agents）"]
        L2A["文献核实 Agent<br/>DeepSeek + Crossref<br/>真实 DOI 核查 · 零编造"]
        L2B["计算与对账 Agent<br/>DeepSeek V4 Pro<br/>24h 跑批 · 数字真值表"]
        L2C["出版级修图 Agent<br/>Kimi For Coding<br/>看图自查 · 消除遮挡"]
        L2D["交叉二审 Agent<br/>GLM-5.3<br/>只读盲审 · 矛盾清单"]
    end
    L2A & L2B & L2C & L2D --> L3
    subgraph L3["L3 Skills 与标准模板层（Skills & Protocol）"]
        S1["GOAL_*.md 任务契约"]
        S2["5模块逻辑预处理模板"]
        S3["≤2500字重写原料包"]
        S4["LaTeX→DOCX 双倍行距管线"]
    end
    L3 --> L4
    subgraph L4["L4 基础设施与看门狗层（Infra & Watchdog）"]
        I1["tmux + aoe 会话隔离"]
        I2["hub-worker-notify 自动回报"]
        I3["hub-leader-failover 额度接管"]
        I4["scan_secrets.py 脱敏门禁"]
    end
```

---

## 2. 精准角色分工矩阵（Who Does What）

| 科研环节 | 负责角色 | 推荐模型 | 核心职责与硬红线 |
|---|---|---|---|
| **选题立意 & 逻辑主线** | 总控大脑 | Gemini / Claude | 确立唯一科学问题、审定方法合理性、决定哪部分砍掉/降级 |
| **文献检索 & 真伪核实** | 文献 Agent | DeepSeek + Crossref | 逐条核验真实 DOI/卷期页，未核实强制标 `[待核]`，严禁编造 |
| **数值模拟 & 批处理** | 计算 Agent | DeepSeek V4 Pro (API) | 24h 后台跑批、净室复现、输出唯一数字真值表 |
| **图件绘制 & 看图自查** | 视觉 Agent | Kimi For Coding | 出版级配色与布局、自查文字重叠与图号顺序 |
| **初稿压缩 & 矛盾抓取** | 预处理 Agent | DeepSeek / GLM | 不润色正文，把长稿压成 ≤2500 字《逻辑与矛盾清单》 |
| **语言组织 & 终稿重写** | 首席编辑 | Gemini (Low/Med) | 只读原料包，一篇一新窗，去翻译腔、统一口径、消除自相矛盾 |
| **多轮交叉二审 & 脱敏** | 独立审稿人 | GLM-5.3 + 脚本 | 只读盲审、数字对账、脱敏黑名单 0 命中、CRC/SHA256 校验 |

---

## 3. Skills 与模板调用机制（How Skills Work）

系统不靠“长对话记忆”维持规范，而是通过**声明式文件契约（Skills + GOAL）**驱动：
1. **Skill 固化方法论**：如 `latex_docx` 排版规范、`5 模块逻辑预处理`、`脱敏扫描门禁`；
2. **GOAL 驱动自治**：每个工作区放一份 ≤15 行的 `GOAL.md`，写死输入、输出路径与验收标准；
3. **事件驱动唤醒（零轮询）**：`hub-worker-notify` 监听所有 `aoe` 会话，Worker 从 `running` 变 `idle` 时自动给总控发 `[中枢回报]`，总控验收合格再推下一阶段。

---

## 4. 从 0 到可发表标准的 6 阶段多轮审核闭环

1. **阶段 1 · 文献与问题锁定**：文献 Agent 输出 A 级含 DOI 文献表 → 总控确立唯一研究空白。
2. **阶段 2 · 净室计算与物理检验**：计算 Agent 跑批并做物理单调性/相关性自检（防止符号反、伪影污染）。
3. **阶段 3 · 五模块逻辑预处理**：预处理 Agent 输出 ≤2500 字矛盾清单（抓出断链、重复、过度外推）。
4. **阶段 4 · 唯一数字真值表（重写原料包）**：锁定全稿唯一统计口径，淘汰所有旧版冲突数字。
5. **阶段 5 · 低耗重写与多轮交叉审稿**：首席编辑按原料包重写 `.tex`/`.md` → 独立审稿人只读盲审 → 视觉 Agent 看图修图。
6. **阶段 6 · 一键出版编译与脱敏交付**：`LaTeX/Markdown → PDF & 两倍行距 DOCX` → 过 `scan_secrets.py`（0 命中）与 `zip -T` / `SHA256` 校验。
