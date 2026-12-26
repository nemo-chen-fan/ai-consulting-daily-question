# AI 咨询 ZPD 每日学习归档

> 基于维果茨基「最近发展区」（Zone of Proximal Development, ZPD）理论的每日深度文章归档。  
> 格式兼容 **GitHub / Obsidian / Quartz**，文末理解检验题可直接用于主动回忆与 **FSRS** 间隔重复复习。

## 目录索引

| Day | 日期 | 主题 | 难度 | 领域标签 | 掌握状态 | 文件 |
| :---: | :---: | :--- | :---: | :--- | :---: | :--- |
| 1 | 2026-12-22 | 复合误差、串联崩溃与「可控自治」：Workflow vs. Agent | L2 | AI咨询, Agent架构, 可靠性工程, Eval | 待作答 | [2026-12-22-compounding-errors-and-workflows.md](daily/2026-12-22-compounding-errors-and-workflows.md) |
| 2 | 2026-12-23 | 上下文工程与「长上下文」幻觉：RAG 与 Prompt Caching 经济学 | L2 | AI咨询, 上下文工程, RAG, 单位经济学 | 待作答 | [2026-12-23-context-engineering-and-rot.md](daily/2026-12-23-context-engineering-and-rot.md) |
| 3 | 2026-12-25 | RAG 评估与「引用忠实度」：RAGAS 与 LLM-as-a-Judge 偏差 | L2 | AI咨询, RAG评估, 幻觉治理, LLM-as-a-Judge | 待作答 | [2026-12-25-rag-eval-faithfulness-and-llm-judge.md](daily/2026-12-25-rag-eval-faithfulness-and-llm-judge.md) |
| 4 | 2026-12-26 | LLM 推理系统与单位经济学：Prefill/Decode、KV Cache 与 Goodput | L2 | AI咨询, 推理系统, KV Cache, 单位经济学 | 待作答 | [2026-12-26-llm-inference-kv-cache-and-goodput.md](daily/2026-12-26-llm-inference-kv-cache-and-goodput.md) |

## 目录结构

```text
ai-consulting-daily-question/
├── README.md               # 总览索引表
├── zpd_learning_log.md     # 防重与难度校准日志
├── daily/                  # 每日推送完整 Markdown 归档（含 YAML Frontmatter）
├── docs/                   # 跨工具复刻方法论与说明文档
│   └── codex-replication-methodology.md
└── concepts/               # （可选）后续按需沉淀的常青概念卡片
```

## 同步到本地 `D:\AI项目开发\AI咨询问题每日归档\antigravity`

在 Windows PowerShell 中执行一次：

```powershell
git clone https://github.com/nemo-chen-fan/ai-consulting-daily-question.git "D:\AI项目开发\AI咨询问题每日归档\antigravity"
```

之后每天执行 `git pull`（或配置 Windows 任务计划程序每天 08:05 自动拉取），即可同步云端最新归档。