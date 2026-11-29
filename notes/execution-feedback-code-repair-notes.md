# 执行反馈真的能稳定提升小模型代码修复吗？受控实验与统计边界

> 对应项目：[Devilsssssss/execution-feedback-code-repair](https://github.com/Devilsssssss/execution-feedback-code-repair)  
> 语言：简体中文 · [返回主页](../README_zh.md)

---

## 1. 研究问题

“把执行报错反馈给模型让它多轮修复”直觉上总是有效的，但对于参数规模较小的代码修复模型，这种增益究竟是**稳定可复现的真实能力提升**，还是受限于数据分布、测试泄漏或样本方差的偶然现象？

---

## 2. 受控数据与沙箱隔离

为了剥离混杂因素，实验在数据与执行层做了严格控制：

1. **受控数据集（1,241 条）**：基于真实错误与 AST 合成错误构建等规模受控样本，确保对比实验在可比难度与错误类型分布下进行。
2. **双层沙箱隔离（Docker / Bubblewrap）**：在隔离沙箱中运行修复补丁，严格区分**公开测试（Public Tests）**与**隐藏测试（Hidden Tests）**，避免模型利用隐藏测试信息或污染宿主机状态。

---

## 3. 统计显著性评测

在 **HumanEvalFix（143 例）** 基准上，除了报告常规通过率外，进一步使用三类配对统计方法刻画结论边界：

- **Paired Bootstrap（配对自助法）**：估计性能差异的置信区间；
- **Permutation Test（置换检验）**：检验组间差异是否显著高于随机扰动；
- **McNemar Test**：针对同一批题目的成对成败切换进行精确显著性检验。

---

## 4. 延伸阅读与代码

- 完整沙箱脚本、数据构建管线与统计评测代码见主仓库：[execution-feedback-code-repair](https://github.com/Devilsssssss/execution-feedback-code-repair)
