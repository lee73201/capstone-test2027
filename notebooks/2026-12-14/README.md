# EMGNN 癌症相关基因预测 · Colab 代码归档

2026 年 12 月 14 日整理。按研究阶段阅读即可。七份文件保留原始单元格顺序和源码，移除了执行输出、运行计数和 Colab 会话元数据。根目录的早期版本单独保留。

## 文件导航

### 1. 基线环境与初次复现

[cpdbEMGNN_Baseline_Reproduction.ipynb](cpdbEMGNN_Baseline_Reproduction.ipynb) · 40 个单元格

配置 Colab、下载数据并处理原始代码兼容性。从 CPDB 开始，检查单网和六网流程，随后包含 MULTINET 实验。

### 2. 多网络基线复现

[MULTINETEMGNN_Baseline_Reproduction.ipynb](MULTINETEMGNN_Baseline_Reproduction.ipynb) · 17 个单元格

接续 MULTINET 的 GAT 实验，并在 PCNET、STRING、IREF 和 IREF_2015 上分别运行 GCN、GAT，统一保存日志和预测。

### 3. 文本融合主实验

[EMGNN_IREF_LLM_Embedding_Pilot.ipynb](EMGNN_IREF_LLM_Embedding_Pilot.ipynb) · 90 个单元格

从 IREF 扩展到六网。比较 TF-IDF、语义向量、拼接、门控、固定 75/25 后融合、动态赋权与残差修正。还包含长度对照、排名诊断、划分审计、归因试点和 Reactome 富集代码。部分单元格为重复探索，建议分段阅读。

### 4. 功能证据抽取初版

[EMGNN_LLM_Evidence_2047_Independent.ipynb](EMGNN_LLM_Evidence_2047_Independent.ipynb) · 10 个单元格

让 Qwen 根据整段基因描述输出八类功能对应的证据句索引。保留用于排查连续输出的位置和格式偏差。

### 5. 功能证据抽取第二版

[EMGNN_LLM_Evidence_2047_Independent_v2.ipynb](EMGNN_LLM_Evidence_2047_Independent_v2.ipynb) · 10 个单元格

对每句话单独分类并保留可追溯的证据句。在 CPDB、IREF 和 STRING 上与关键词、向量和融合方法配对比较。优先使用此版，先运行挂载和只读结果单元即可查看已有归档。

### 6. 图架构对照

[EMGNN_Architecture_2047.ipynb](EMGNN_Architecture_2047.ipynb) · 21 个单元格

在 CPDB 设置下区分简化预实验与完整 EMGNN 正式批次，比较 GCN、GATv2、GPS 及去掉全局注意力的版本。预实验验证指标与正式测试指标须分开解读。

### 7. 归因与补充实验续跑

[EMGNN_2047_Evening_Resume_20261213.ipynb](EMGNN_2047_Evening_Resume_20261213.ipynb) · 3 个单元格

先查看进程和日志。确认旧进程停止后才可续跑，顺序为 IREF 冻结 GCN 的积分梯度归因、CPDB 原版 GAT 对照、GPS Local 探索性评分。

## 运行前须知

2047 是方法开发基准，已用于方法选择。文件名中的 Independent 表示单独的 Notebook，不代表独立外部验证。

本目录只归档代码。请按实际环境调整 Google Drive 路径，并准备对应实验的输入、划分、冻结检查点和结果 ZIP。续跑本另外依赖 Drive 中的 resume_2047.sh、run_ig.py 和各架构目录的 run.py。请勿对整套文件直接执行“全部运行”。
