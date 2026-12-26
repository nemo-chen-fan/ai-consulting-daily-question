# ZPD 每日学习记录（AI 咨询方向）

> 用途：记录已探讨的主题、核心概念、难度等级、参考来源与用户作答反馈，避免重复并支持维果茨基「最近发展区」动态难度校准。

---

## Day 1 — 2026-12-22
- **主题**：复合误差、串联崩溃与「可控自治」——为什么 AI 咨询项目应该从工作流（Workflow）而非全自主智能体（Agent）起步？
- **难度等级**：L2（进阶概念与原理建构）
- **核心概念**：
  - 串联系统的复合误差数学（$P_{\text{total}} = \prod p_i \approx p^n$）
  - 可靠性工程：串联（Series）vs. 并联冗余（Parallel Redundancy）与共模失效（Common-Mode Failure）
  - Anthropic《Building effective AI agents》五种工作流模式与 Agent 边界
  - Sierra τ-bench 的可靠性指标：`pass@k` vs. `pass^k` 及任务异质性导致的均值陷阱
  - 法律责任归属案例：*Moffatt v. Air Canada*, 2024 BCCRT 149
- **参考来源**：
  - https://www.anthropic.com/research/building-effective-agents
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://arxiv.org/pdf/2406.12045
  - https://mlq.ai/glossary/pass-at-k/
  - https://interactivetextbooks.tudelft.nl/risk-reliability/reliability-system/overview.html
  - https://en.wikipedia.org/wiki/Redundancy_(engineering)
  - https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada
- **用户作答/反馈**：待作答

---

## Day 2 — 2026-12-23
- **主题**：上下文工程与「长上下文」幻觉——为什么把 100 万 Token 全塞进模型，依然替代不了 RAG 与信息架构设计？
- **难度等级**：L2（进阶概念与原理建构）
- **核心概念**：
  - 注意力预算（Attention Budget）与上下文腐烂（Context Rot）
  - 位置偏差：Lost in the Middle（U 型曲线效应）
  - 跨学科联想：认知科学中的工作记忆（Working Memory）与干扰理论（表征叠加、特征覆写）
  - 上下文经济学：Prompt Caching 前缀缓存计费（1.25x/2x 写入、0.1x 读取、TTL 盈亏平衡点）与前缀失效陷阱
  - 咨询选型矩阵：长上下文直塞 vs. RAG 检索 vs. 分层上下文工程（Compaction / Tool Clearing / 混合架构）
- **参考来源**：
  - https://arxiv.org/abs/2307.03172
  - https://www.trychroma.com/research/context-rot
  - https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
  - https://platform.claude.com/docs/en/build-with-claude/prompt-caching
  - https://platform.claude.com/cookbook/misc-prompt-caching
  - https://en.wikipedia.org/wiki/Working_memory
  - https://en.wikipedia.org/wiki/Cognitive_load
  - https://technspire.com/en/blog/anthropic-prompt-caching-pricing-mechanics
- **用户作答/反馈**：待作答

---

## Day 3 — 2026-12-25
- **主题**：RAG 评估与「引用忠实度」——为什么「答案看起来很对」不等于能上线交付？
- **难度等级**：L2（进阶概念与原理建构）
- **核心概念**：
  - 检索与生成解耦评估（RAGAS）：Faithfulness（原子断言拆解）、Answer Relevance、Context Precision
  - LLM-as-a-Judge 的三大系统偏差：位置偏差（Position Bias）、冗长偏差（Verbosity Bias）、自我强化偏差（Self-Enhancement Bias）
  - 位置对调双跑（A,B / B,A）与人工抽样校准
  - Anthropic Contextual Retrieval 检索失败率基线（5.7% → 3.7% → 2.9% → 1.9%）
- **参考来源**：
  - https://arxiv.org/abs/2309.15217
  - https://arxiv.org/abs/2306.05685
  - https://www.anthropic.com/news/contextual-retrieval
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
- **用户作答/反馈**：待作答

---

## Day 4 — 2026-12-26
- **主题**：LLM 推理系统与单位经济学——为什么「买卡自建开源模型」并不总比调 API 便宜？
- **难度等级**：L2（进阶概念与原理建构）
- **核心概念**：
  - Prefill（Compute-bound / TTFT）与 Decode（Memory-bandwidth-bound / TPOT）两阶段物理瓶颈及 Roofline 算术强度拐点（H100 SXM ~295 FLOPs/byte）
  - KV Cache 显存估算公式（70B GQA 320 KiB/token）与碎片浪费（60%–80% → <4%）
  - 跨学科联想：操作系统虚拟内存分页（PagedAttention）与电力系统峰谷备用容量（「空转税」）
  - PD 分离与 Goodput 指标（DistServe：同 SLO 约束下最高 7.4× 请求容量或 12.6× 更紧 SLO）
  - 自建私有化部署 vs. 商业 API 的盈亏平衡估算（有效单价 = 固定总成本 / 实际有效 Token 量）
- **参考来源**：
  - https://arxiv.org/abs/2309.06180
  - https://arxiv.org/abs/2401.09670
  - https://arxiv.org/abs/2211.05102
  - https://blog.vllm.ai/2023/06/20/vllm.html
  - https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/
  - https://www.nvidia.com/en-us/data-center/h100/
- **用户作答/反馈**：待作答
