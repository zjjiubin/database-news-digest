# 数据库研究追踪简报

- 生成时间：2026-12-10 14:59:55 UTC
- 跟踪渠道：arXiv cs.DB、PVLDB、PACMMOD、ICDE、CIDR、DBLP
- 本次纳入论文：81 篇
- 来源分布：arXiv cs.DB 38 篇；PVLDB 23 篇；PACMMOD 20 篇

## 本期最值得优先阅读

1. [Exploiting Structural Properties for Efficient Constraint-Aware HNSW Hyperparameter Tuning](https://dl.acm.org/doi/pdf/10.1145/3837111)
   - 来源：PACMMOD | 日期：2026-09-24 | 评分：22 | 分类：查询优化
   - 为什么值得看：有系统实现，带生产环境信号，关注吞吐，关注延迟
   - 摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
2. [Colossus: An In-Memory Storage System Tailored for Lifelong User Behavior Sequences](https://www.vldb.org/pvldb/vol20/p692-xie.pdf)
   - 来源：PVLDB | 日期：2026-11-01 | 评分：22 | 分类：查询优化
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
5. [Oasis: Hiding the Cost of Querying Parquet Files in the Datapath](https://www.vldb.org/pvldb/vol20/p941-dann.pdf)
   - 来源：PVLDB | 日期：2026-11-01 | 评分：20 | 分类：OLAP / 分析执行
   - 为什么值得看：有系统实现，有实验评估，带生产环境信号，关注吞吐
   - 摘要判断：这篇工作主要落在 OLAP / 分析执行。更偏系统实现。
6. [Optimizing Queries with Approximate Common Subexpressions](https://www.vldb.org/pvldb/vol20/p623-bruno.pdf)
   - 来源：PVLDB | 日期：2026-11-01 | 评分：20 | 分类：查询优化、OLAP / 分析执行
   - 为什么值得看：有系统实现，有实验评估，贴近真实场景
   - 摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
7. [Towards Data-Centric Counterfactual Analysis](https://www.vldb.org/pvldb/vol20/p849-pei.pdf)
   - 来源：PVLDB | 日期：2026-11-01 | 评分：20 | 分类：查询优化
   - 为什么值得看：有系统实现，有原型实现，贴近真实场景，涉及代价模型
   - 摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
8. [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/pdf/2612.02918v1.pdf)
   - 来源：arXiv cs.DB | 日期：2026-12-02 | 评分：20 | 分类：查询优化、OLAP / 分析执行
   - 为什么值得看：有系统实现，有实验评估，关注吞吐，关注延迟
   - 摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。

## 存储引擎

- [Eliminating the Hidden Cost of Zone Management in ZNS SSDs](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf)
  来源：PVLDB | 日期：2026-10-01 | 评分：20 | 作者：Teona Bagashvili, Tarikul Islam Papon, Subhadeep Sarkar, Manos Athanassoulis
  为什么重要：有系统实现，带基准测试，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [Dual-Density: Trading Cycles for Memory in the Buffer Pool](https://www.vldb.org/pvldb/vol20/p748-laspias.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：19 | 作者：Christos Laspias, Andrew Pavlo, Jignesh M. Patel
  为什么重要：有系统实现，关注吞吐，关注延迟，涉及压缩
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](https://arxiv.org/pdf/2612.01727v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：18 | 作者：Chaoyi Chen, Qiange Wang, Zihan Wang, Jingqi Gao
  为什么重要：有系统实现，带基准测试，贴近真实场景
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Isolation-Aware Migration from Legacy Relational Databases to Distributed SQL: Measuring and Containing Transaction Retry Risk in AI-Assisted Modernization](https://arxiv.org/pdf/2612.04651v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：18 | 作者：Sharath Chandra Kampili
  为什么重要：有系统实现，带基准测试，带生产环境信号，关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [Alloy: Fault-Tolerant ANN Search at Near-Zero Storage Overhead via Redundancy Unification](https://www.vldb.org/pvldb/vol20/p496-bi.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：17 | 作者：Chao Bi, Xiaoqi Li, Bosen Yang, Sai Huang
  为什么重要：有系统实现，带生产环境信号
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [Closing the Hole with OzoneKV: Supporting Multiple Writers in Embedded Key-Value Stores](https://www.vldb.org/pvldb/vol20/p734-zheng.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：17 | 作者：Xinying Zheng, Oliver Rogalski, Indranil Gupta
  为什么重要：有系统实现，有实验评估，关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。更偏系统实现。
- [BranchBenchV2 for Agentic Data Workloads](https://arxiv.org/pdf/2612.09305v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-06 | 评分：17 | 作者：Elaine Ang, Sam Weldon, In Keun Kim, Dhiaa Mejdi
  为什么重要：有系统实现，带基准测试，有实验评估
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Trigger-Aware-Finechop: Serializable Execution of Chopped Transactions in the Presence of Triggers](https://arxiv.org/pdf/2612.02127v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：16 | 作者：Zenon Zacouris, Benedikt Jutz, Ralf Reussner, Maribel Acosta
  为什么重要：有系统实现，带基准测试
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Mind the Buffer: Dissecting the LSM-Buffer Design Space](https://www.vldb.org/pvldb/vol20/p784-chen.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：14 | 作者：Boao Chen, Shubham Kaushik, Subhadeep Sarkar
  为什么重要：关注吞吐
  摘要判断：这篇工作主要落在 存储引擎。建议先看问题定义和实验设置。
- [Introducing Branched-Database TDD: Copy-on-Write Branching as the Missing Economics of Test-Driven Development on Real Data](https://arxiv.org/pdf/2612.12223v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-07 | 评分：14 | 作者：Kevin Hartman, Pramod Sadalage, Surya Sai Turaga
  为什么重要：带基准测试，带生产环境信号
  摘要判断：这篇工作主要落在 存储引擎。摘要里有较强实验评估信号。

## 查询优化

- [Exploiting Structural Properties for Efficient Constraint-Aware HNSW Hyperparameter Tuning](https://dl.acm.org/doi/pdf/10.1145/3837111)
  来源：PACMMOD | 日期：2026-09-24 | 评分：22 | 作者：Geon Choi, Hoeun Lee, Jaeyoung Do
  为什么重要：有系统实现，带生产环境信号，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [Colossus: An In-Memory Storage System Tailored for Lifelong User Behavior Sequences](https://www.vldb.org/pvldb/vol20/p692-xie.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：22 | 作者：Enrui Zhao, Yunfeng Zhao, Minhui Xie, Yuanhui Luo
  为什么重要：有系统实现，带生产环境信号，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [StaleFlow: Staleness-Aware Data Management for Mitigating Data Skewness in Fully Disaggregated RL Post-Training](https://dl.acm.org/doi/pdf/10.1145/3837125)
  来源：PACMMOD | 日期：2026-09-24 | 评分：20 | 作者：Haoyang Li, Sheng Lin, Fangcheng Fu, Yuming Zhou
  为什么重要：有系统实现，有实验评估，关注吞吐，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [Optimizing Queries with Approximate Common Subexpressions](https://www.vldb.org/pvldb/vol20/p623-bruno.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：20 | 作者：Nicolas Bruno, César A. Galindo-Legaria, Milind M. Joshi
  为什么重要：有系统实现，有实验评估，贴近真实场景
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Towards Data-Centric Counterfactual Analysis](https://www.vldb.org/pvldb/vol20/p849-pei.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：20 | 作者：Bryce Bern, Hsi-Wen Chen, Ming-Syan Chen, Tianlong Chen
  为什么重要：有系统实现，有原型实现，贴近真实场景，涉及代价模型
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/pdf/2612.02918v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：20 | 作者：Zhengle Wang, Hanxu Yan, Weizheng Wang, Kyoungmin Kim
  为什么重要：有系统实现，有实验评估，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Eidos: Latent-Space Predictive Learning for Time-Series Foundation Models](https://www.vldb.org/pvldb/vol20/p720-jin.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：19 | 作者：Xinxing Zhou, Qingren Yao, Yiji Zhao, Chenghao Liu
  为什么重要：有系统实现，带基准测试，贴近真实场景，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](https://arxiv.org/pdf/2612.04539v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：19 | 作者：Hassan Kandil, Carol Hanna, Justyna Petke
  为什么重要：有系统实现，带基准测试，有实验评估，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [InferQ: A Database-Oriented Benchmark for Quantum Circuits Simulation](https://dl.acm.org/doi/pdf/10.1145/3837116)
  来源：PACMMOD | 日期：2026-09-24 | 评分：18 | 作者：Andrei Ilinescu, Aadi Patwardhan, Rihan Hai
  为什么重要：有系统实现，带基准测试，有实验评估，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。
- [MetaSieve: Faster Relational Deep Learning through SQL-Based Metapath Selection](https://www.vldb.org/pvldb/vol20/p636-khan.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：18 | 作者：Fahim Shahriar Khan, Ashraf Aboulnaga
  为什么重要：有系统实现，带基准测试，有实验评估，涉及连接处理
  摘要判断：这篇工作主要落在 查询优化。更偏系统实现。

## OLAP / 分析执行

- [Oasis: Hiding the Cost of Querying Parquet Files in the Datapath](https://www.vldb.org/pvldb/vol20/p941-dann.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：20 | 作者：Jonas Dann, Luca Tagliavini, Gustavo Alonso
  为什么重要：有系统实现，有实验评估，带生产环境信号，关注吞吐
  摘要判断：这篇工作主要落在 OLAP / 分析执行。更偏系统实现。
- [Optimizing Queries with Approximate Common Subexpressions](https://www.vldb.org/pvldb/vol20/p623-bruno.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：20 | 作者：Nicolas Bruno, César A. Galindo-Legaria, Milind M. Joshi
  为什么重要：有系统实现，有实验评估，贴近真实场景
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/pdf/2612.02918v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：20 | 作者：Zhengle Wang, Hanxu Yan, Weizheng Wang, Kyoungmin Kim
  为什么重要：有系统实现，有实验评估，关注吞吐，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [Embrace Overfitting: Memory-Augmented Query Costing at Databricks](https://www.vldb.org/pvldb/vol20/p826-zhang.pdf)
  来源：PVLDB | 日期：2026-11-01 | 评分：19 | 作者：Yuhao Zhang, Eric Liang, Supun Nakandala, Siddharth Taneja
  为什么重要：有系统实现，带生产环境信号，关注延迟
  摘要判断：这篇工作主要落在 OLAP / 分析执行。更偏系统实现。
- [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](https://arxiv.org/pdf/2612.04539v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-02 | 评分：19 | 作者：Hassan Kandil, Carol Hanna, Justyna Petke
  为什么重要：有系统实现，带基准测试，有实验评估，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [SHIBA: Benchmarking In-Database ML Inference over Images and Relational Data](https://arxiv.org/pdf/2612.09408v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-06 | 评分：19 | 作者：Douglass Oscarson, Jaykumar Tandel, Lulu Xie, Jia Zou
  为什么重要：有系统实现，带基准测试，有实验评估，关注延迟
  摘要判断：这篇工作主要落在 OLAP / 分析执行。更偏系统实现。
- [YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](https://arxiv.org/pdf/2612.01727v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：18 | 作者：Chaoyi Chen, Qiange Wang, Zihan Wang, Jingqi Gao
  为什么重要：有系统实现，带基准测试，贴近真实场景
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [SemMV: Materialized Views for Semantic Query Processing over Evolving Data](https://arxiv.org/pdf/2612.05260v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-03 | 评分：18 | 作者：Wanting Li, Hengze Lu, Zixin Wei, Shanghao Liu
  为什么重要：有系统实现，贴近真实场景，关注延迟
  摘要判断：这篇工作主要落在 查询优化、OLAP / 分析执行。更偏系统实现。
- [BranchBenchV2 for Agentic Data Workloads](https://arxiv.org/pdf/2612.09305v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-06 | 评分：17 | 作者：Elaine Ang, Sam Weldon, In Keun Kim, Dhiaa Mejdi
  为什么重要：有系统实现，带基准测试，有实验评估
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。
- [Trigger-Aware-Finechop: Serializable Execution of Chopped Transactions in the Presence of Triggers](https://arxiv.org/pdf/2612.02127v1.pdf)
  来源：arXiv cs.DB | 日期：2026-12-01 | 评分：16 | 作者：Zenon Zacouris, Benedikt Jutz, Ralf Reussner, Maribel Acosta
  为什么重要：有系统实现，带基准测试
  摘要判断：这篇工作主要落在 存储引擎、OLAP / 分析执行。更偏系统实现。

## 说明

- PVLDB 只输出 VLDB 官方域名链接；若没有可验证 PDF，则回退到对应 volume 的官方 contributions 页面。
- PACMMOD 使用 OpenAlex 摘要，并根据 DOI 生成 ACM PDF 直链。
- ICDE 与 CIDR 通过 DBLP 发现最新届次，再用 DOI/标题到 OpenAlex 补摘要。
- 当前排序依据：来源权重、和你关注方向的相关度、系统实现/实验/生产信号。
- 标题保留原文，报告说明统一使用中文。
