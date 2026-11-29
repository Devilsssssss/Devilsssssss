<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header-zh.svg">
    <img src="./assets/profile-header-zh.svg" width="100%" alt="钱柯彤 — 智能体强化学习与可验证大模型智能体" />
  </picture>
</div>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="mailto:18387417302@163.com">18387417302@163.com</a> · 📍 上海 · 🤖 Agentic RL
</p>

---

### 👋 关于我

你好，我是**钱柯彤**！我关注如何让大模型智能体在可验证的环境中，通过与工具和状态交互，学习更可靠的决策策略。我的工作围绕 **Agentic Reinforcement Learning（智能体强化学习）**、多轮工具调用、后训练与严格评测展开，也尤其关注那些会让实验结果“看起来有效、实际不可复现”的问题，例如**策略捷径**、**组内奖励零方差**、**模式塌缩**和**数据泄漏**。

相比只追求单次分数，我更喜欢从失败现象出发建立可检验假设，通过受控探针定位根因，再用离线轨迹重放和多 Seed 统计验证改进是否真实存在。🔍

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🎓 教育背景

| 时间 | 院校 | 学历与亮点 |
| :--- | :--- | :--- |
| `2027.09 — 2030.06` | **中国科学技术大学（USTC）** | 信息科学技术学院 · 电子信息（专硕） · *拟入学* |
| `2023.09 — 2027.06` | **东华大学（211）** | 信息与智能科学学院 · 通信工程（学士） · GPA **4.57 / 5.00** · 排名 **2 / 96** |

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🔬 研究兴趣

- 🎯 **Agentic Reinforcement Learning**：面向工具调用大模型智能体的多轮策略优化、稀疏奖励、探索机制与训练稳定性
- 🧩 **可验证智能体环境**：具有真实状态、可执行工具、策略约束和独立终态检查的任务环境
- 🛠️ **大模型后训练与诊断**：SFT、LoRA / QLoRA、GRPO、组内方差分析、策略捷径检测与模式塌缩定位
- 📏 **可靠的智能体评测**：离线轨迹重放、防数据泄漏划分、多 Seed 复验与配对统计分析

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/workflow-sketch-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/workflow-sketch-zh.svg">
    <img src="./assets/workflow-sketch-zh.svg" width="100%" alt="研究工作流：失败探针诊断 -> 可验证环境 -> 后训练优化 -> 重放与统计" />
  </picture>
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 📌 近期关注

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/now-sketch-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/now-sketch-zh.svg">
    <img src="./assets/now-sketch-zh.svg" width="100%" alt="近期关注：多轮信用分配、失败模式诊断与可复现评测" />
  </picture>
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🚀 精选项目

| 项目 | 研究聚焦 | 验证与规模 | 核心结果 |
| :--- | :--- | :--- | :--- |
| **[可验证 Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)** | 多轮工具调用 RL | `108` 项测试 · `120/120` 离线重放 | 盲测双 Seed 严格成功率 **+25.8 pp** / **+19.2 pp** |
| **[执行反馈代码修复研究](https://github.com/Devilsssssss/execution-feedback-code-repair)** | 代码修复后训练 | `1,241` 受控数据 · Docker / bwrap | 多 Seed 复验未能确认稳定的修复率增益 |

#### 1. [可验证 Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)
<a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml"><img src="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml/badge.svg" alt="测试状态" /></a>
<a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Devilsssssss/verifiable-tool-agent-rl?style=flat-square&color=334155" alt="MIT 许可证" /></a>

- **环境设计**：有状态 SQLite 环境，覆盖 **5 类零售任务**与 **10 个可执行工具**，独立检查数据库终态、策略合规、目标订单与理由码。
- **可复现性**：**120/120** 条轨迹均通过确定性离线重放审计；**108** 项自动化测试保障环境与验证器不变量。
- **实验结论**：消除了 SFT 的首项捷径（**+37.5 pp**），最终稀疏奖励 **GRPO** 在实体完全隔离的 120 题盲测集上取得双 Seed 严格成功率增益：**+25.8 pp**（`61 → 92/120`, 95% CI `[+18.3, +33.3]`）与 **+19.2 pp**（`68 → 91/120`, 95% CI `[+11.7, +26.7]`）。

<details>
<summary>🔍 手绘架构图与核心实验发现</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/proj-rl-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/proj-rl-sketch.svg">
    <img src="./assets/proj-rl-sketch.svg" width="100%" alt="可验证 Tool-Agent RL 架构图" />
  </picture>
</p>

> 不依赖表面的文本匹配，而是对每条轨迹的数据库终态变更与业务策略合规性进行独立审计。完整技术笔记见：[verifiable-tool-agent-rl-notes.md](./notes/verifiable-tool-agent-rl-notes.md)。

</details>

#### 2. [执行反馈代码修复研究](https://github.com/Devilsssssss/execution-feedback-code-repair)
<a href="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml"><img src="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml/badge.svg" alt="CI 状态" /></a>

- **研究问题**：系统评估执行反馈能否为小参数代码修复模型带来稳定、可复现的真实增益。
- **数据与沙箱**：基于真实错误和 AST 合成错误构建 **1,241** 条等规模受控数据；在 **Docker / Bubblewrap** 沙箱中严格隔离公开与隐藏测试。
- **统计评测**：在 **HumanEvalFix (143)** 上结合配对 Bootstrap、置换检验和 McNemar 检验评估结果边界。

<details>
<summary>🔍 手绘架构图与核心实验发现</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/proj-repair-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/proj-repair-sketch.svg">
    <img src="./assets/proj-repair-sketch.svg" width="100%" alt="执行反馈代码修复架构图" />
  </picture>
</p>

> 通过 Docker / Bubblewrap 严格隔离公开与隐藏测试，并结合配对统计检验，将真实修复能力与数据分布伪影区分开来。完整技术笔记见：[execution-feedback-code-repair-notes.md](./notes/execution-feedback-code-repair-notes.md)。

</details>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 📝 技术笔记

- 📓 **[从零方差奖励到 +25.8 pp：可验证 Tool-Agent RL 的环境与诊断笔记](./notes/verifiable-tool-agent-rl-notes.md)** — 失败模式诊断、四重独立验证与离线重放方法论。
- 📓 **[执行反馈真的能稳定提升小模型代码修复吗？受控实验与统计边界](./notes/execution-feedback-code-repair-notes.md)** — 1,241 条受控数据构建、沙箱隔离与配对显著性检验。

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### ⚙️ 技术栈

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&theme=dark&perline=8" />
    <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&theme=light&perline=8" alt="Python、PyTorch、SQLite、Docker、Git、GitHub、Linux 和 VS Code" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tech-sketch-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/tech-sketch-zh.svg">
    <img src="./assets/tech-sketch-zh.svg" width="100%" alt="后训练与强化学习、沙箱与严格评测技术栈" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Devilsssssss/Devilsssssss/blob/output/github-snake-dark.svg?raw=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/Devilsssssss/Devilsssssss/blob/output/github-snake.svg?raw=true" />
    <img src="https://github.com/Devilsssssss/Devilsssssss/blob/output/github-snake.svg?raw=true" width="100%" alt="Contribution Snake" />
  </picture>
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-sketch-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-sketch-zh.svg">
    <img src="./assets/footer-sketch-zh.svg" width="100%" alt="构建可审计的环境，训练增益可复现的智能体。" />
  </picture>
</p>
