# Research-Agent-Hub

> **Multi-Model, 24/7 Autonomous Research Orchestrator (`tmux` + `aoe` + Feishu + Auto-Failover)**
>
> 一套在 20+ 真实科研/工程项目并行实战中打磨出来的**多 Agent 科研中枢开源框架**：用飞书远程指挥多个大模型（Gemini / Claude / DeepSeek / GLM / Kimi），自动监控任务完成、自动切换限额模型、自动生成进度看板。

## 核心亮点
- **零 Token 巡检与自动回报**：`hub-worker-notify` + `hub-patrol-lite` 实时监控所有 Agent 会话状态，谁跑完立刻唤醒中枢验收。
- **多模型故障自动接管（Failover）**：主中枢撞 5h 限额或断连时，`hub-leader-failover` 自动唤醒备用中枢无缝接管。
- **飞书双向遥控**：手机发条飞书消息即可给终端里的 Agent 派活并收半小时巡检简报。
- **极省 Token 的五模块论文/报告预处理范式**：国产模型先压缩长文为 ≤2500 字《重写原料包》，大脑模型一次定稿，节省 70% 上下文开销。

## 快速开始
```bash
cp .env.example .env
# 填入你自己的路径与飞书配置（严禁提交 .env）
```

## 脚本清单（`scripts/`）
| 脚本 | 作用 |
|---|---|
| `hub-board` | 扫描各项目目录与会话状态，生成 `BOARD.md` 共享看板 |
| `hub-feishu` | 命令行发飞书私聊（文本/文件），供各脚本调用 |
| `hub-feishu-inbox` | 常驻轮询飞书私聊，把新指令贴进 leader 的 tmux 窗格 |
| `hub-worker-notify` | 事件驱动监听 worker 会话，跑完/报错立即唤醒中枢 |
| `hub-patrol-lite` | 零 LLM 定时巡检：空闲会话催办、待确认操作、磁盘/余额告警 |
| `hub-aoe-worker` | 一条命令起 aoe+tmux worker 并选好模型 |
| `hub-leader-failover` | 主中枢限额/断连时自动接管到备用模型会话 |

所有脚本通过环境变量配置（见 `.env.example`），无任何硬编码个人路径。

> **安全声明**：本仓库仅包含纯框架代码与合成示例，不含任何真实工程数据、密钥或个人隐私。
