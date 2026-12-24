---
title: "AI 咨询 ZPD 每日学习与归档工作流：跨工具复刻方法论（Antigravity → Codex）"
date: 2026-12-24
type: methodology
tags:
  - AI咨询
  - ZPD
  - 工作流复刻
  - Codex
  - Antigravity
  - 自动化归档
---

# AI 咨询 ZPD 每日学习与归档工作流：复刻到 Codex 的方法论

> **核心结论：是的，底层架构完全相似，可以直接同构复刻。**  
> 本质上这不是某一个工具的专属功能，而是一套 **“纯文本 Markdown + Git 同步 + 定时触发 + ZPD 提示词契约”** 的通用自动化学习流水线。无论是 Antigravity、Codex（本地 CLI 或云端 Agent），还是 GitHub Actions，都只需要替换「触发层」和「鉴权方式」。

---

## 一、五层通用架构（从 Antigravity 映射到 Codex）

| 层级 | 核心职责 | Antigravity 现有实现 | 复刻到 Codex 的等价实现 |
| :--- | :--- | :--- | :--- |
| **1. 存储层（唯一事实源）** | 持久化文章、索引、防重日志 | GitHub 仓库 + `daily/*.md` + `README.md` + `zpd_learning_log.md` | 同一个或独立 Git 仓库（建议**独立子目录/仓库**避免冲突） |
| **2. 目录隔离层** | 多 Agent 并行不互相覆盖 | `D:\AI项目开发\AI咨询问题每日归档\antigravity\` | `D:\AI项目开发\AI咨询问题每日归档\codex\` |
| **3. 触发层（Scheduler）** | 每天北京时间 08:00 自动执行 | Antigravity 云端定时任务（`0 8 * * *` `Asia/Shanghai`） | **本地 Codex**：Windows 任务计划程序 / `cron`；**云端 Codex / GitHub**：GitHub Actions `schedule: cron: '0 0 * * *'`（UTC 00:00 = 北京时间 08:00） |
| **4. 认知生成层（Prompt 契约）** | 读日志防重 → 核实来源 → 写文章 → 出 3 道非开放题 → 写文件 | 对话内置定时 Prompt | `AGENTS.md` / 系统 Prompt + 自动化执行脚本调用 `codex exec` |
| **5. 同步与复习层** | 落盘到 Windows `D:\` 盘并支持回顾 | 云端 `git push` + Windows `SyncAntigravityZPD` 每天 08:05 `git pull` | 本地 Codex 可**直接写 `D:\` 盘**（省掉中转），并可选 `git push` 备份；Obsidian / Quartz / FSRS 统一打开父目录即可 |

---

## 二、多 Agent 并行的两种目录与防重策略

在 `D:\AI项目开发\AI咨询问题每日归档\` 下同时跑 **Antigravity** 和 **Codex** 时，推荐采用以下结构：

```text
D:\AI项目开发\AI咨询问题每日归档\
├── antigravity\                         # Git 仓库：nemo-chen-fan/ai-consulting-daily-question（云端自动 push → 本机 08:05 pull）
│   ├── README.md
│   ├── zpd_learning_log.md
│   └── daily\
├── codex\                               # Codex 专属归档目录（本地直写，或关联独立 Git 仓库）
│   ├── AGENTS.md                        # 固化 Codex 的写作规范与防重规则
│   ├── README.md
│   ├── zpd_learning_log.md
│   └── daily\
└── codex-replication-methodology.md     # 本方法论文档（可从 antigravity\docs\ 复制到这里）
```

### 防止两个 Agent 推送重复主题的规则
* **最简做法（推荐）**：让 Codex 每天启动时**同时只读扫描**：
  1. `antigravity\zpd_learning_log.md`（另一条线的历史选题）
  2. `codex\zpd_learning_log.md`（自己的历史选题）
* **职责错位互补（进阶，认知收益翻倍）**：
  * **Antigravity** 聚焦：**底层技术原理、架构权衡、Eval 与单位经济学**
  * **Codex** 聚焦：**行业落地案例拆解、咨询方法论/提案框架、数据治理与合规实务、可运行原型/计算脚本**

---

## 三、复刻到 Codex 的 4 步落地指南

### 方案 1：本地 Codex（最简单，直接写 `D:\` 盘）
适合电脑每天 08:00 开机或手动唤醒时运行：

1. **建立专属目录**：在 `D:\AI项目开发\AI咨询问题每日归档\` 下新建 `codex\` 与 `codex\daily\`。
2. **写入 `codex\AGENTS.md`（固化契约）**：把下方「第四节：标准 Prompt 契约」粘贴进 `AGENTS.md`，让 Codex 每次启动自动遵守格式、YAML Frontmatter、防重和引用核实规则。
3. **用 PowerShell 一键测试单次运行**（以非交互方式调用 Codex CLI）：
   ```powershell
   codex exec -C "D:\AI项目开发\AI咨询问题每日归档\codex" "读取 AGENTS.md 以及 ../antigravity/zpd_learning_log.md 和 ./zpd_learning_log.md，执行今日 ZPD 文章生成与归档。"
   ```
   > 提示：确认你本地 `codex` CLI 版本支持 `exec` / 非交互参数以及联网搜索权限。
4. **注册 Windows 计划任务（每天 08:10，错开 Antigravity 的 08:05 拉取）**：
   ```powershell
   $action = New-ScheduledTaskAction -Execute "codex" -Argument 'exec -C "D:\AI项目开发\AI咨询问题每日归档\codex" "读取 AGENTS.md 以及 ../antigravity/zpd_learning_log.md 和 ./zpd_learning_log.md，执行今日 ZPD 文章生成与归档。"'
   $trigger = New-ScheduledTaskTrigger -Daily -At "08:10"
   Register-ScheduledTask -TaskName "SyncCodexZPD" -Action $action -Trigger $trigger -Force
   ```

### 方案 2：云端 Codex / GitHub Actions（关机也能跑）
与 Antigravity 的方案 B 完全一致：
1. 在 GitHub 建一个新仓库（如 `ai-consulting-daily-codex`），或复用同一仓库的不同分支/目录（不推荐同分支双写，避免 `git push` 冲突）。
2. 用 **Fine-grained PAT**（仅勾选该仓库 `Contents: Read and write`）或 GitHub Actions 内置 `GITHUB_TOKEN`。
3. 设置定时触发器：`cron: '0 0 * * *'`（UTC 00:00 = 北京时间 08:00）。
4. 本机 Windows 配一条 `SyncCodexZPD` 任务每天 `08:05` 执行 `git pull --ff-only`。

---

## 四、可复用的标准 Prompt 契约（可直接粘贴进 `AGENTS.md`）

```markdown
你是一位深耕 AI 咨询领域的首席认知导师。请基于维果茨基的「最近发展区」（ZPD）理论，每天为我撰写一篇拓展认知边界的深度文章并完成本地归档。

【执行步骤】
1. 读记录与防重：
   - 读取 `../antigravity/zpd_learning_log.md`（若存在）和 `./zpd_learning_log.md`（若存在）。
   - 确保今日主题与两份日志中的历史主题均不重复。
   - 根据以往答题反馈动态调整难度（默认 L2；答对且轻松则升至 L3；未作答或有误区则保持新意并强化脚手架）。
2. 核实来源：
   - 通过联网检索核实关键论文、报告、官方文档的真实 URL；严禁编造标题、作者、年份或链接。
3. 撰写文章（中文）：
   - 开头标明：【今日主题】、【知识定位（已知 → 拓展边界）】、【当前难度等级】。
   - 包含：核心机制拆解、真实企业/工程案例、2–3 个引导式反问、至少 1 个跨学科联想。
   - 文末附「参考来源」真实链接列表。
   - 文末提出 3 个具体、可回答且非开放性的检验题（不要直接给答案）。
4. 归档写入：
   - 保存为 `daily/YYYY-MM-DD-<english-slug>.md`，顶部附标准 YAML Frontmatter（title、date、day、difficulty、domain、status: pending_review、related）。
   - 更新 `README.md` 目录索引表。
   - 追加更新 `./zpd_learning_log.md`。
```

---

## 五、统一查阅与抗遗忘复习（推荐）

因为 `antigravity\` 和 `codex\` 都在同一个父目录 `D:\AI项目开发\AI咨询问题每日归档\` 下：
- **统一阅读**：直接用 **Obsidian** 打开父目录 `D:\AI项目开发\AI咨询问题每日归档\`，一个 Vault 同时管理两条线的全部归档、标签与双链。
- **抗遗忘复习**：在 Obsidian 中安装 **Spaced Repetition / FSRS** 插件，把两个 Agent 每天生成的 **3 道非开放题**统一纳入复习队列。
- **发布知识站（可选）**：接入开源 **[Quartz](https://github.com/jackyzha0/quartz)** + GitHub Pages，一键生成带全文搜索和知识图谱的个人网站。
