# 数据库研究追踪简报

- 生成时间：2026-12-07 09:22:58 UTC
- 跟踪渠道：arXiv cs.DB、PVLDB、PACMMOD、ICDE、CIDR、DBLP
- 本次纳入论文：79 篇
- 来源分布：arXiv cs.DB 36 篇；PVLDB 23 篇；PACMMOD 20 篇

## 本期最值得优先阅读

1. [OceanBase Bacchus: A High-Performance and Scalable Cloud-Native Shared Storage Architecture for Multi-Cloud](https://www.vldb.org/pvldb/vol19/p4089-xu.pdf)
   - 来源：PVLDB | 日期：2026-08-01 | 评分：22 | 分类：存储引擎、OLAP / 分析执行
   - 为什么值得看：有系统实现，带生产环境信号，涉及解耦式架构
   - 摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
2. [Exploiting Structural Properties for Efficient Constraint-Aware HNSW Hyperparameter Tuning](https://dl.acm.org/doi/pdf/10.1145/3837111)
   - 来源：PACMMOD | 日期：2026-09-24 | 评分：22 | 分类：查询优化
   - 为什么值得看：有系统实现，带生产环境信号，关注吞吐，关注延迟
   - 摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
3. [StaleFlow: Staleness-Aware Data Management for Mitigating Data Skewness in Fully Disaggregated RL Post-Training](https://dl.acm.org/doi/pdf/10.1145/3837125)
   - 来源：PACMMOD | 日期：2026-09-24 | 评分：20 | 分类：查询优化
   - 为什么值得看：有系统实现，有实验评估，关注吞吐，涉及连接处理
   - 摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
4. [Eliminating the Hidden Cost of Zone Management in ZNS SSDs](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf)
   - 来源：PVLDB | 日期：2026-10-01 | 评分：20 | 分类：存储引擎
   - 为什么值得看：有系统实现，带基准测试，关注吞吐，关注延迟
   - 摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
5. [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/pdf/2612.02918v1.pdf)
   - 来源：arXiv cs.DB | 日期：2026-12-02 | 评分：20 | 分类：查询优化、OLAP / 分析执行
   - 为什么值得看：有系统实现，有实验评估，关注吞吐，关注延迟
   - 摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
6. [Rethinking Query Optimization for Multi-Agent Systems](https://www.vldb.org/pvldb/vol20/p46-kaoudi.pdf)
   - 来源：PVLDB | 日期：2026-09-01 | 评分：19 | 分类：查询优化
   - 为什么值得看：有系统实现，贴近真实场景，关注延迟，涉及连接处理
   - 摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
7. [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](https://arxiv.org/pdf/2612.04539v1.pdf)
   - 来源：arXiv cs.DB | 日期：2026-12-02 | 评分：19 | 分类：查询优化、OLAP / 分析执行
   - 为什么值得看：有系统实现，带基准测试，有实验评估，关注延迟
   - 摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
8. [Prune Early, Intersect Fast: PRISM, a Prefix-Based Radix Integer Set with Morphing Nodes](https://www.vldb.org/pvldb/vol20/p53-riedl.pdf)
   - 来源：PVLDB | 日期：2026-09-01 | 评分：18 | 分类：OLAP / 分析执行
   - 为什么值得看：带基准测试，贴近真实场景，关注吞吐
   - 摘要判断：这篇工作主要落在 OLAP / 分析执行。摘要里有较强实验评估信号。

## 存储引擎

- [OceanBase Bacchus: A High-Performance and Scalable Cloud-Native Shared Storage Architecture for Multi-Cloud](https://www.vldb.org/pvldb/vol19/p4089-xu.pdf)
  来源：PVLDB | 日期：2026-08-01 | 评分：22 | 作者：Quanqing Xu, Mingqiang Zhuang, Chuanhui Yang, Quanwei Wan
  为什么重要：有系统实现，带生产环境信号，涉及解耦式架构
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Eliminating the Hidden Cost of Zone Management in ZNS SSDs](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf)
  来源：PVLDB | 日期：2026-10-01 | 评分：20 | 作者：Teona Bagashvili, Tarikul Islam Papon, Subhadeep Sarkar, Manos Athanassoulis
  为什么重要：有系统实现，带基准测试，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](https://arxiv.org/pdf/2612.01727v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：18 | 作者：Chaoyi Chen, Qiange Wang, Zihan Wang, Jingqi Gao
  为什么重要：有系统实现，带基准测试，贴近真实场景
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Isolation-Aware Migration from Legacy Relational Databases to Distributed SQL: Measuring and Containing Transaction Retry Risk in AI-Assisted Modernization](https://arxiv.org/pdf/2612.04651v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：18 | 作者：Sharath Chandra Kampili
  为什么重要：有系统实现，带基准测试，带生产环境信号，关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [Beyond the Bulk-Load Honeymoon: Longitudinal Benchmarking of Learned Indexes Under Sustained Storage Workloads](https://arxiv.org/pdf/2611.36532v1.pdf)
  来源：arXiv cs.DB | 日期：2026-11-26 | 评分：17 | 作者：Emmilly Immaculate Namuganga, Laurent Bindschaedler
  为什么重要：带基准测试，贴近真实场景，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 存储引擎。摘要里有较强实验评估信号。
- [CORAL: Cross-Modal Vector Retrieval via Incremental Graph Construction at Scale](https://www.vldb.org/pvldb/vol20/p95-wan.pdf)
  来源：PVLDB | 日期：2026-10-01 | 评分：16 | 作者：Shu Wan, Guoyu Hu, Yifan Wu, Ke Chen
  为什么重要：有系统实现，关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [ExpHash: Scaling KV-Stores with the Explosive Growth of Memory Capacity via Schedulable Hash Table Expansion](https://www.vldb.org/pvldb/vol20/p367-liu.pdf)
  来源：PVLDB | 日期：2026-10-01 | 评分：16 | 作者：Jen-Kuang Liu, Sheng‐De Wang
  为什么重要：有系统实现，关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [Kaviar: Auditable and Privacy-Preserving Cross-Chain Transfers](https://www.vldb.org/pvldb/vol20/p191-ren.pdf)
  来源：PVLDB | 日期：2026-10-01 | 评分：16 | 作者：Kunpeng Ren, Nhut-Minh Ho, Tien Tuan Anh Dinh, Quang-Trung Ta
  为什么重要：有系统实现，关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [RedMem-Store: Characterizing and Optimizing Storage Engine for LLM User Memory at Production Scale](https://arxiv.org/pdf/2611.35522v1.pdf)
  来源：arXiv cs.DB | 日期：2026-11-26 | 评分：16 | 作者：Bing Tian, Xiao Chen, Haikun Liu, Rui Ma
  为什么重要：有系统实现，带生产环境信号，关注延迟
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [Where Should the Vectors Live? Locality-Aware Retrieval for RAG on Geo-Distributed SQL](https://arxiv.org/pdf/2611.38297v2.pdf)
  来源：arXiv cs.DB | 日期：2026-11-27 | 评分：16 | 作者：Sharath Chandra Kampili, Abhilash Rao Mesala, Ramakrishna Kommineni
  为什么重要：带生产环境信号，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 存储引擎。和真实业务或生产环境关联较强。

## 查询优化

- [Exploiting Structural Properties for Efficient Constraint-Aware HNSW Hyperparameter Tuning](https://dl.acm.org/doi/pdf/10.1145/3837111)
  来源：PACMMOD | 日期：2026-09-24 | 评分：22 | 作者：Geon Choi, Hoeun Lee, Jaeyoung Do
  为什么重要：有系统实现，带生产环境信号，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [StaleFlow: Staleness-Aware Data Management for Mitigating Data Skewness in Fully Disaggregated RL Post-Training](https://dl.acm.org/doi/pdf/10.1145/3837125)
  来源：PACMMOD | 日期：2026-09-24 | 评分：20 | 作者：Haoyang Li, Sheng Lin, Fangcheng Fu, Yuming Zhou
  为什么重要：有系统实现，有实验评估，关注吞吐，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/pdf/2612.02918v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：20 | 作者：Zhengle Wang, Hanxu Yan, Weizheng Wang, Kyoungmin Kim
  为什么重要：有系统实现，有实验评估，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Rethinking Query Optimization for Multi-Agent Systems](https://www.vldb.org/pvldb/vol20/p46-kaoudi.pdf)
  来源：PVLDB | 日期：2026-09-01 | 评分：19 | 作者：Zoi Kaoudi, Ioana Giurgiu
  为什么重要：有系统实现，贴近真实场景，关注延迟，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](https://arxiv.org/pdf/2612.04539v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：19 | 作者：Hassan Kandil, Carol Hanna, Justyna Petke
  为什么重要：有系统实现，带基准测试，有实验评估，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [InferQ: A Database-Oriented Benchmark for Quantum Circuits Simulation](https://dl.acm.org/doi/pdf/10.1145/3837116)
  来源：PACMMOD | 日期：2026-09-24 | 评分：18 | 作者：Andrei Ilinescu, Aadi Patwardhan, Rihan Hai
  为什么重要：有系统实现，带基准测试，有实验评估，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [CAMP-HNSW: Hardware-Topological Co-Design for OOD-Robust ANNS via Cache Alignment and Targeted Rewiring](https://www.vldb.org/pvldb/vol20/p438-park.pdf)
  来源：PVLDB | 日期：2026-10-01 | 评分：18 | 作者：Huijun Jin, Sanghyun Park
  为什么重要：有系统实现，有实验评估，关注吞吐，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [SemMV: Materialized Views for Semantic Query Processing over Evolving Data](https://arxiv.org/pdf/2612.05260v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-03 | 评分：18 | 作者：Wanting Li, Hengze Lu, Zixin Wei, Shanghao Liu
  为什么重要：有系统实现，贴近真实场景，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Alignment-Guided Largest Table Overlap Size Estimation](https://dl.acm.org/doi/pdf/10.1145/3837095)
  来源：PACMMOD | 日期：2026-09-24 | 评分：17 | 作者：Ge Lee, Sicong Huang, Zhifeng Bao, Shazia Wasim Sadiq
  为什么重要：带基准测试，贴近真实场景，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。摘要里有较强实验评估信号。
- [Tree+DAG: An Efficient Index for Resistance Distance Computation on Core-Periphery Graphs](https://dl.acm.org/doi/pdf/10.1145/3837129)
  来源：PACMMOD | 日期：2026-09-24 | 评分：17 | 作者：Meihao Liao, Bao Xing, Ronghua Li, Guoren Wang
  为什么重要：有实验评估，贴近真实场景，关注延迟
  摘要判断：这篇工作主要落在 查询优化。摘要里有较强实验评估信号。

## OLAP / 分析执行

- [OceanBase Bacchus: A High-Performance and Scalable Cloud-Native Shared Storage Architecture for Multi-Cloud](https://www.vldb.org/pvldb/vol19/p4089-xu.pdf)
  来源：PVLDB | 日期：2026-08-01 | 评分：22 | 作者：Quanqing Xu, Mingqiang Zhuang, Chuanhui Yang, Quanwei Wan
  为什么重要：有系统实现，带生产环境信号，涉及解耦式架构
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/pdf/2612.02918v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：20 | 作者：Zhengle Wang, Hanxu Yan, Weizheng Wang, Kyoungmin Kim
  为什么重要：有系统实现，有实验评估，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](https://arxiv.org/pdf/2612.04539v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：19 | 作者：Hassan Kandil, Carol Hanna, Justyna Petke
  为什么重要：有系统实现，带基准测试，有实验评估，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Prune Early, Intersect Fast: PRISM, a Prefix-Based Radix Integer Set with Morphing Nodes](https://www.vldb.org/pvldb/vol20/p53-riedl.pdf)
  来源：PVLDB | 日期：2026-09-01 | 评分：18 | 作者：Adrian Riedl, Thomas Neumann
  为什么重要：带基准测试，贴近真实场景，关注吞吐
  摘要判断：这篇工作主要落在 OLAP / 分析执行。摘要里有较强实验评估信号。
- [YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](https://arxiv.org/pdf/2612.01727v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：18 | 作者：Chaoyi Chen, Qiange Wang, Zihan Wang, Jingqi Gao
  为什么重要：有系统实现，带基准测试，贴近真实场景
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [SemMV: Materialized Views for Semantic Query Processing over Evolving Data](https://arxiv.org/pdf/2612.05260v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-03 | 评分：18 | 作者：Wanting Li, Hengze Lu, Zixin Wei, Shanghao Liu
  为什么重要：有系统实现，贴近真实场景，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Trigger-Aware-Finechop: Serializable Execution of Chopped Transactions in the Presence of Triggers](https://arxiv.org/pdf/2612.02127v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：16 | 作者：Zenon Zacouris, Benedikt Jutz, Ralf Reussner, Maribel Acosta
  为什么重要：有系统实现，带基准测试
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [ZipFlow: A Compiler-Based Framework to Unleash Compressed Data Movement for Modern GPUs](https://www.vldb.org/pvldb/vol19/p3888-yeo.pdf)
  来源：PVLDB | 日期：2026-08-01 | 评分：15 | 作者：Gwangoo Yeo, Zhiyang Shen, Wei Cui, Matteo Interlandi
  为什么重要：关注延迟，涉及压缩
  摘要判断：这篇工作主要落在 OLAP / 分析执行。适合关注分析执行链路。
- [Algebraic Subgraph Counting](https://dl.acm.org/doi/pdf/10.1145/3837094)
  来源：PACMMOD | 日期：2026-09-24 | 评分：15 | 作者：Qiuyu Guo, Jianye Yang, Wenjie Zhang, Hanchen Wang
  为什么重要：主题高度相关
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。建议先看问题定义和实验设置。
- [Efficient Querying of Maximum Connectivity-Based Quasi-Cliques in Large Graphs](https://dl.acm.org/doi/pdf/10.1145/3837110)
  来源：PACMMOD | 日期：2026-09-24 | 评分：15 | 作者：Yang Liu, Hejiao Huang, Kaiqiang Yu, Shengxin Liu
  为什么重要：主题高度相关
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。建议先看问题定义和实验设置。

## 说明

- PVLDB 只输出 VLDB 官方域名链接；若没有可验证 PDF，则回退到对应 volume 的官方 contributions 页面。
- PACMMOD 使用 OpenAlex 摘要，并根据 DOI 生成 ACM PDF 直链。
- ICDE 与 CIDR 通过 DBLP 发现最新届次，再用 DOI/标题到 OpenAlex 补摘要。
- 当前排序依据：来源权重、和你关注方向的相关度、系统实现/实验/生产信号。
- 标题保留原文，报告说明统一使用中文。
