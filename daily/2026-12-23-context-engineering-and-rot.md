---
title: "上下文工程与「长上下文」幻觉——为什么把 100 万 Token 全塞进模型，依然替代不了 RAG 与信息架构设计？"
date: 2026-12-23
day: 2
difficulty: L2
domain:
  - AI咨询
  - 上下文工程
  - RAG
  - 单位经济学
status: pending_review
related:
  - "[[2026-12-22-compounding-errors-and-workflows]]"
---

# Day 2：上下文工程与「长上下文」幻觉

- **知识定位**：基于「RAG 检索增强、大窗口模型特性、Prompt 撰写」→ 拓展至「注意力预算与上下文腐烂（Context Rot）机制、认知科学的工作记忆类比、以及 Prompt Caching（前缀缓存）的单位经济学与失效陷阱」
- **难度等级**：L2（进阶概念与原理建构）

## 一、底层原理：为什么「能塞进去」不等于「能用好」？

1. **位置偏差：Lost in the Middle**：[Liu et al. (2023/2024)](https://arxiv.org/abs/2307.03172) 揭示了 U 型性能曲线——关键信息在开头或结尾表现最好，埋在中间准确率显著下降。
2. **注意力预算与 Context Rot**：[Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) 将上下文定义为有限的“注意力预算”。[Chroma Research (2025)](https://www.trychroma.com/research/context-rot) 实测 18 个前沿模型发现：远在窗口塞满之前，输入变长就会导致输出质量滑坡。**长度只是表象，信噪比才是自变量。**

## 二、跨学科联想：工作记忆与干扰理论

人类用有限容量的**工作记忆**（对应 Context Window）处理当前任务，用海量**长期记忆**（对应 RAG / 数据库）按需检索。过多噪声会引发**表征叠加**与**特征覆写**，挤占推理带宽。

## 三、Prompt Caching 的单位经济学与失效陷阱

以 Anthropic 官方前缀缓存为例：
- 未缓存输入：`1.0x`
- 缓存写入：5 分钟 TTL `1.25x`，1 小时 TTL `2.0x`
- 缓存读取（命中）：`0.1x`（最高降本 90%，首字延迟降低 2 倍以上）
- **陷阱**：KV Cache 依赖前缀完全一致。在 `system` Prompt **最开头**拼接动态时间戳或 `session_id`，会导致全量缓存未命中。

## 四、选型速查矩阵

| 场景特征 | 推荐架构 | 核心理由 |
| :--- | :--- | :--- |
| < 100K Token、高度稳定、需全局交叉推理 | 长上下文 + Prompt Caching | 避免切片割裂上下文，命中后成本延迟极低 |
| 语料大、高频更新、含细粒度权限（ACL） | RAG（混合检索 + 重排） | 防止 Context Rot，且在检索层天然隔离权限 |
| 长程多轮 Agent | 上下文工程（检索 + Compaction + 清理旧输出） | 控制注意力预算 |

## 五、参考来源

1. Liu, N. F. et al. (2023/2024). *Lost in the Middle*. https://arxiv.org/abs/2307.03172
2. Chroma Research (2025). *Context Rot*. https://www.trychroma.com/research/context-rot
3. Anthropic (2025). *Effective context engineering for AI agents*. https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
4. Anthropic Docs. *Prompt caching*. https://platform.claude.com/docs/en/build-with-claude/prompt-caching
5. Anthropic Cookbook. *Prompt caching*. https://platform.claude.com/cookbook/misc-prompt-caching
6. Technspire (2026). *Prompt caching pricing mechanics*. https://technspire.com/en/blog/anthropic-prompt-caching-pricing-mechanics
7. Wikipedia. *Working memory*. https://en.wikipedia.org/wiki/Working_memory
8. Wikipedia. *Cognitive load*. https://en.wikipedia.org/wiki/Cognitive_load

## 五、理解检验题（主动回忆 / FSRS）

1. **【定量计算：缓存盈亏平衡点】** 10 万 Token 固定前缀，1 小时 TTL（写入 `2.0x`，读取 `0.1x`，未缓存 `1.0x`）。
   - 当 $N=2$ 时，启用缓存比不启用更省钱还是更贵？（写出两边费率总和）
   - 最少需要查询多少次（整数 $N$）才开始比不缓存更省钱？
2. **【单选：缓存失效诊断】** 8 万 Token 产品文档放 `system` 并开缓存，命中率却为 0%，哪项修改最有效？
   - A. 把 `temperature` 从 `0.7` 改到 `0.0`
   - B. 把拼在 `system` **最开头**的 `{{timestamp}} | {{session_id}}` 挪到**用户消息末尾**
   - C. 把 8 万 Token 拆 8 段随机打乱顺序
   - D. 在 `system` 最前面加上“请忽略无关内容”
3. **【单选：结论辨析】** 关于《Context Rot》与《Lost in the Middle》，哪一项唯一正确？
   - A. 只要没超窗口上限，准确率就不会下降
   - B. 关键事实放正中间注意力最高
   - C. 远未填满窗口时，无关 Token 也会稀释注意力导致准确率下降，提升检索信噪比更具杠杆效应
   - D. 上下文腐烂只出现在开源小模型中
