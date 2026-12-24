---
title: "复合误差、串联崩溃与「可控自治」——为什么 AI 咨询项目应该从工作流（Workflow）而非全自主智能体（Agent）起步？"
date: 2026-12-22
day: 1
difficulty: L2
domain:
  - AI咨询
  - Agent架构
  - 可靠性工程
  - Eval评估
status: pending_review
related:
  - "[[2026-12-23-context-engineering-and-rot]]"
---

# Day 1：复合误差、串联崩溃与「可控自治」

- **知识定位**：基于「Prompt 调优、大模型 Demo 搭建、业务流程梳理」→ 拓展至「概率系统的串联可靠性数学、Workflow 与 Agent 的架构边界、以及 `pass@k` 与 `pass^k` 的企业级验收逻辑」
- **难度等级**：L2（进阶概念与原理建构）

## 一、核心原理：串联系统的「复合误差」数学

假设一个业务流程由 $n$ 个相互独立、且必须全部做对才算成功的串联步骤组成，每一步的独立成功率都是 $p$，那么端到端一次性成功的概率是：

$$P_{\text{total}} = p^n$$

| 单步成功率 $p$ | 5 步串联 | 10 步串联 | 20 步串联 |
| :---: | :---: | :---: | :---: |
| **90%** | 59.0% | 34.9% | 12.2% |
| **95%** | 77.4% | 59.9% | **35.8%** |
| **99%** | 95.1% | 90.4% | 81.8% |

单步 95% 在 20 步流程里仅有 35.8% 的端到端成功率，且每一步出错都会向后续传递脏状态，放大 Token 消耗与重试延迟。

## 二、跨学科联想：可靠性工程（串联 vs. 并联冗余与共模失效）

- **串联**放大脆弱性；**独立并联冗余**能提升可靠性（两个独立模块各 $p=0.90$，组合可达 $1-(1-0.90)^2=99\%$）。
- **共模失效（Common-Mode Failure）**：若两个节点共享同一个模型盲区或过期知识库，错误高度相关而非独立，简单“同模型双采样”无法实现理论冗余收益。

## 三、架构选型与真实案例

- **Anthropic 五种 Workflow 模式**：Prompt Chaining、Routing、Parallelization、Orchestrator-Workers、Evaluator-Optimizer。优先确定性编排 + Gate 校验，仅在路径不可预知时交给自主 Agent。
- **法律责任案例**：*Moffatt v. Air Canada*（2024 BCCRT 149）裁定航空公司对官网聊天机器人的虚假陈述承担赔偿责任——AI 不是独立背锅的法律实体。
- **评估指标案例**：Sierra τ-bench 提出 `pass^k`（连续 $k$ 次全部成功）对比 `pass@k`（至少 1 次成功）。GPT-4o 零售客服基准 `pass^1 = 61.2%`，但 `pass^8 < 25%`。

## 四、参考来源

1. Anthropic (2024). *Building effective AI agents*. https://www.anthropic.com/research/building-effective-agents
2. Anthropic (2026). *Demystifying evals for AI agents*. https://www.anthropic.com/research/demystifying-evals-for-ai-agents
3. Yao et al. / Sierra Research (2024). *τ-bench*. https://arxiv.org/pdf/2406.12045
4. MLQ.ai Glossary (2026). *pass@k vs pass^k*. https://mlq.ai/glossary/pass-at-k/
5. TU Delft Open Textbook. *System Reliability*. https://interactivetextbooks.tudelft.nl/risk-reliability/reliability-system/overview.html
6. Wikipedia. *Redundancy (engineering)*. https://en.wikipedia.org/wiki/Redundancy_(engineering)
7. Wikipedia. *Moffatt v. Air Canada (2024 BCCRT 149)*. https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada
8. MemX (2026). *Why AI Agents Fail: The 95% Trap*. https://memx.app/blog/why-ai-agents-fail-compounding-errors/
9. Towards Data Science (2026). *The Math That's Killing Your AI Agent*. https://towardsdatascience.com/the-math-thats-killing-your-ai-agent/

## 五、理解检验题（主动回忆 / FSRS）

1. **【定量与架构判断】** 某流程共 10 步，每步独立成功率 90%。比较单次无重试通过前 5 步的概率（$0.90^5$）与直接通过 10 步的概率（$0.90^{10}$），前者约是后者的几倍？
2. **【均值陷阱】** 任务 A（$p_A=1.0$）、任务 B（$p_B=0.4$），平均 `pass^1 = 70%`。分别算出 $0.70^2$ 与真实 `pass^2`（两任务各自 $p^2$ 均值），并说明真实值更高还是更低？
3. **【单选：共模失效】** 双节点使用同一基础模型、同一 Prompt、同一知识库，仅设 temperature=0.7 各跑一遍：最准确的判断是？
   - A. 只要 temperature > 0 就严格独立，漏检率必为 1%
   - B. 无法消除共模失效，若知识库过时或模型有盲区可能犯同一个错，实际可靠性低于 99%
   - C. 引入人工复核后 $p^n$ 自动失效
   - D. 同模型双采样的独立性一定高于异构模型
