---
title: "LLM 推理系统与单位经济学——为什么「买卡自建开源模型」并不总比调 API 便宜？"
date: 2026-12-26
day: 4
difficulty: L2
domain:
  - AI咨询
  - 推理系统
  - KV Cache
  - 单位经济学
status: pending_review
related:
  - "[[2026-12-22-compounding-errors-and-workflows]]"
  - "[[2026-12-23-context-engineering-and-rot]]"
  - "[[2026-12-25-rag-eval-faithfulness-and-llm-judge]]"
---

# Day 4：LLM 推理系统与单位经济学

- **知识定位**：基于「Day 2 上下文工程、KV Cache 前缀缓存计费」→ 拓展至「Prefill / Decode 两阶段物理瓶颈与 Roofline 算术强度、KV Cache 显存公式与 PagedAttention、PD 分离与 Goodput，以及自建私有化部署 vs. 商业 API 的单位经济学盈亏平衡逻辑」
- **难度等级**：L2（进阶概念与原理建构）

## 一、核心原理：LLM 推理不是「一道工序」，而是两道瓶颈截然相反的工序

当客户拿着 GPU 标称算力表（例如「一张卡有近千 TFLOPS 算力」）去算自建大模型账本时，最容易踩的第一个坑，是把推理当成均匀的浮点运算。事实上，[NVIDIA 推理优化技术博客](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)与 [Pope et al. (2022) Google Transformer 推理分析](https://arxiv.org/abs/2211.05102)均指出，自回归 LLM 推理分为两个物理瓶颈完全不同的阶段：

| 维度 | **Prefill（预填充阶段）** | **Decode（逐词解码阶段）** |
| :--- | :--- | :--- |
| **执行方式** | 一次性并行处理全部输入 Token，生成首个输出 Token 并写入 KV Cache | 逐个 Token 串行自回归生成，每步把新 Token 的 K/V 追加到缓存 |
| **核心计算形态** | 矩阵-矩阵乘（GEMM），权重被大量输入 Token 复用 | 小批量矩阵-向量乘（GEMV），算术强度极低 |
| **主要瓶颈** | **Compute-bound（算力受限）** | **Memory-bandwidth-bound（显存带宽受限）** |
| **对应 SLO 指标** | **TTFT**（Time to First Token，首字延迟） | **TPOT**（Time per Output Token，每输出 Token 延迟） |

用硬件的 **Roofline（屋顶线）模型**做个量级直觉：根据 [NVIDIA H100 官方规格页](https://www.nvidia.com/en-us/data-center/h100/)，H100 SXM（80GB HBM3）的显存带宽为 **3.35 TB/s**，BF16/FP16 稠密 Tensor Core 峰值约 **989 TFLOPS**（启用结构化稀疏时标称 1,979 TFLOPS）。两者相除得到**算术强度拐点（Ridge Point）**：

$$\frac{989 \times 10^{12}\text{ FLOP/s}}{3.35 \times 10^{12}\text{ B/s}} \approx \mathbf{295\text{ FLOPs/byte}}$$

而在 BF16（每参数 2 字节）单并发（`batch size = 1`）Decode 时，每从 HBM 读入 1 个参数（2 字节）只做约 1 次乘加（2 FLOPs），算术强度仅约 **1 FLOP/byte**——比算力拐点低了近两个数量级。结果是：**Tensor Core 大部分时间都在等显存把权重和 KV Cache 搬过来**。这就是为什么不提高有效批大小（Batching），买算力再猛的卡也跑不出低单价。

> **引导式反问 1**：如果客户只问「你们这套 70B 私有化方案能跑到多少 Tokens/s？」却不区分 `TTFT` 和 `TPOT`，也不说明并发批大小与平均输入/输出长度，这个数字在工程验收和成本估算中为什么几乎没有意义？

## 二、KV Cache 显存墙：为什么显存容量比算力更先卡死并发？

为了不在生成第 $N$ 个 Token 时重算前 $N-1$ 个 Token 的注意力键/值向量，推理引擎会把历史 K、V 张量缓存在显存里（即 **KV Cache**）。单条序列每个 Token 的 KV Cache 占用为：

$$\text{KV bytes/token} = 2 \times n_{\text{layers}} \times n_{\text{kv\_heads}} \times d_{\text{head}} \times \text{bytes}$$

其中系数 `2` 对应 Key 和 Value 两个张量。以典型的 70B 级 GQA（Grouped-Query Attention，分组查询注意力）架构为例（80 层、8 个 KV 头、`head_dim = 128`、BF16 即 2 字节/元素）：

$$\text{KV bytes/token} = 2 \times 80 \times 8 \times 128 \times 2 = 327,680\text{ B} = \mathbf{320\text{ KiB/token}}$$

看似不大，但乘上长上下文和并发数就会迅速膨胀：
- 单条 **32K（32,768 tokens）** 请求需占用 **10 GiB** 显存，单条 **128K** 请求需占用 **40 GiB**；
- 70B 模型 BF16 权重本身已占约 **140 GB**，两张 80GB H100（合计 160 GB）光装权重就只剩约 20 GB 余量——在扣除激活值和框架开销后，几乎没有空间并发处理多条长文本请求。
- 如果退回传统的 MHA（64 个 KV 头而非 8 个），KV Cache 会再放大 **8 倍**，单条 128K 请求仅缓存就需要 320 GiB。这正解释了 [Pope et al. (2022)](https://arxiv.org/abs/2211.05102) 中 MQA/GQA 共享 KV 头为何能把可支持上下文长度最高扩展 **32×**。

更隐蔽的杀手是**显存碎片与预留浪费**。传统引擎因为不知道模型最终会输出多少 Token，只能按最大序列长度预先分配连续显存。[UC Berkeley vLLM 团队官方博客](https://blog.vllm.ai/2023/06/20/vllm.html)指出，旧系统因此浪费了 **60%–80%** 的 KV Cache 显存，直接卡死了批大小（Batch Size）和单位成本。

## 三、跨学科联想：OS 虚拟内存分页与电力系统的「峰谷备用容量」

1. **从操作系统虚拟内存到 PagedAttention**：[Kwon et al. (2023) 的 PagedAttention（vLLM）](https://arxiv.org/abs/2309.06180)直接借鉴了操作系统的**虚拟内存与分页（Paging）**思想——把每条请求的 KV Cache 拆成固定大小的物理块（Blocks），通过块表（Block Table）按需非连续映射，只在最后一块产生少量内部碎片。这也天然支持跨请求的**写时复制（Copy-on-Write）前缀共享**，与 Day 2 讲的 Prompt Caching 一脉相承。
2. **从电网峰谷差到自建 GPU 的「空转税」**：企业私有化 GPU 往往按 `7×24 小时` 租用或折旧，就像电厂必须按晚高峰尖峰负荷建装机容量；但内部办公 AI 的真实流量高度集中在工作日白天的几个小时，夜间和周末几乎闲置。**真正决定每百万 Token 成本的不是「压测满载理论单价」，而是全月平均的「有效载荷率 / Goodput」**：

$$\text{有效单价} = \frac{\text{集群月总成本（含卡租/折旧+运维+冗余）}}{\text{月实际有效 Token 量（百万）}}$$

举个简化估算例子（仅作量级演示，非厂商实时报价）：若一套 7×24 运行的私有化推理集群折合 `20 美元/小时`（约 `14,400 美元/月`），假设客户初期日均只消耗 `500 万` Tokens（月 `1.5 亿` Tokens），那么**实际每百万 Token 综合成本高达 `96 美元`**——远高于主流商业 API 的按量付费价格；只有当业务持续把集群利用率推高、摊薄固定成本后，自建才跨过盈亏平衡点。

> **引导式反问 2**：如果一个客户因为「数据保密」坚持买卡自建，同时又要求把每百万 Token 成本做到和公有云 API 一样便宜，顾问在立项前至少应该核查哪两个业务指标？

## 四、真实工程基准：PagedAttention 与 PD 分离（Goodput）

近两年推理引擎的两大里程碑，分别解决了「显存浪费」与「阶段相互干扰」：

| 系统 / 论文 | 核心机制 | 公开论文 / 官方基准结果 |
| :--- | :--- | :--- |
| **vLLM / PagedAttention**（[SOSP 2023, arXiv:2309.06180](https://arxiv.org/abs/2309.06180) & [vLLM Blog](https://blog.vllm.ai/2023/06/20/vllm.html)） | 分页式非连续 KV Cache 管理与按需分配、前缀共享 | KV Cache 显存浪费从 **60%–80%** 降至 **< 4%**；同延迟下吞吐较 FasterTransformer / Orca 提升 **2–4×**（相对早期 HuggingFace Transformers 最高 **24×**，相对当时 TGI 最高 **3.5×**） |
| **PaLM 540B 优化基准**（[MLSys 2023, arXiv:2211.05102](https://arxiv.org/abs/2211.05102)） | 多维并行解析建模 + MQA + int8 权重量化 | 大批量输入处理达 **76% MFU**；低并发解码延迟 **29 ms/token**；MQA 显著缩小 KV 显存使上下文长度最高扩展 **32×** |
| **DistServe**（[OSDI 2024, arXiv:2401.09670](https://arxiv.org/abs/2401.09670)） | **PD 分离（Prefill/Decode Disaggregation）**：将 Prefill 与 Decode 拆到不同 GPU，消除相互干扰并独立配置并行策略 | 以 **Goodput**（`>90%` 请求同时满足 TTFT 与 TPOT 约束的最大请求率）衡量：相比共置 SOTA 系统可服务最多 **7.4×** 请求，或在同等流量下达成最多 **12.6×** 更紧的 SLO |

从咨询视角看，**Goodput 才是唯一诚实的产能指标**。把长文档 Prefill 和短对话 Decode 混跑在同一张卡上，只要突然来一个 32K Prompt 预填充，就会让同批正在生成的几十个用户同时卡顿（TPOT 尖峰抖动）；而按「离线吞吐」验收的集群，上线后往往需要靠大幅超配 GPU 才能勉强保住线上 P99 延迟。

> **引导式反问 3**：如果你的团队想通过 **PD 分离**把 Prefill 和 Decode 拆到两组机器上，那么在网络条件较差（跨机房或低带宽以太网）的情况下，每条请求都要把 Prefill 算好的 KV Cache 传给 Decode 节点，这会引入什么新瓶颈？结合上文的 `320 KiB/token` 算一算量级感受。

## 五、参考来源

1. Kwon, W. et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP 2023). https://arxiv.org/abs/2309.06180
2. Zhong, Y. et al. (2024). *DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving* (OSDI 2024). https://arxiv.org/abs/2401.09670
3. Pope, R. et al. (2022). *Efficiently Scaling Transformer Inference* (MLSys 2023). https://arxiv.org/abs/2211.05102
4. vLLM Team / UC Berkeley Sky Computing Lab (2023). *vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention*. https://blog.vllm.ai/2023/06/20/vllm.html
5. NVIDIA Technical Blog (2023). *Mastering LLM Techniques: Inference Optimization*. https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/
6. NVIDIA Official Specifications. *NVIDIA H100 Tensor Core GPU*. https://www.nvidia.com/en-us/data-center/h100/

## 六、理解检验题（主动回忆 / FSRS）

1. **【定量计算：KV Cache 显存估算】** 某 70B 级 GQA 模型共 80 层、8 个 KV 头、`head_dim = 128`，以 BF16（2 字节/元素）存储 KV Cache。单条长度为 `16,384` tokens 的请求，其 KV Cache 精确占用多少 **GiB**？（提示：$1\text{ GiB} = 1024^3\text{ bytes}$；不计模型权重、激活值与框架开销）
2. **【单选：性能瓶颈诊断】** 在 H100 SXM（BF16 稠密峰值约 989 TFLOPS、HBM3 带宽 3.35 TB/s）上部署对话服务时，监控显示某时段 **TTFT 达标，但 TPOT（每输出 token 延迟）频繁超标，且 GPU 算力利用率（MFU）只有个位数**。以下哪项判断最准确？
   - A. 系统主要处于 Compute-bound（算力受限）状态，应优先关闭 KV Cache 以释放显存
   - B. Decode 阶段属于典型的 Memory-bandwidth-bound（显存带宽受限）任务；并发批大小偏低或 KV Cache 搬运过大时会卡在 HBM 带宽上，即使 Tensor Core 闲置也会出现 TPOT 偏高
   - C. 这说明权重精度过高，只要把 `temperature` 设为 `0` 即可把 TPOT 降到一半
   - D. 给 Prefill 阶段增加更多输入提示词，即可直接把 Decode 的算术强度拉过 Roofline 拐点
3. **【单选：架构权衡与 Goodput】** 某企业客户计划在私有云采购固定规模 GPU 自建模型服务，并要求同时满足严格的 `TTFT` 与 `TPOT` 双指标 SLO。结合 DistServe 原理与推理单位经济学，以下哪项说法唯一正确？
   - A. 评估集群性价比只需看无延迟约束下的「离线最大总吞吐量（Tokens/s）」，无需关注 SLO 约束下的 Goodput
   - B. 把 Prefill 与 Decode 强制混跑在同一批 GPU 上，总能消除两阶段之间的相互干扰并省掉所有调度开销
   - C. Prefill 与 Decode 的计算瓶颈和延迟指标冲突，将两阶段解耦部署并按各自 SLO 优化并行度，才能在满足 `TTFT` 与 `TPOT` 约束下提升单卡有效请求容量（Goodput）
   - D. 只要自建集群的理论满载单价低于商业 API 报价，无论业务峰谷比和实际利用率多低，7×24 小时包卡自建的总账一定更便宜
