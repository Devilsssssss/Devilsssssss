<div align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/profile-header-mobile-zh.svg">
    <img src="./assets/profile-header-zh.svg" width="100%" alt="钱柯彤 — 智能体强化学习与可验证大模型智能体" />
  </picture>
</div>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="mailto:18387417302@163.com"><img src="https://img.shields.io/badge/邮箱-18387417302%40163.com-2563EB?style=flat-square&logo=gmail&logoColor=white" alt="邮箱" /></a>
  <img src="https://img.shields.io/badge/上海-0F766E?style=flat-square&logo=googlemaps&logoColor=white" alt="上海" />
  <img src="https://img.shields.io/badge/研究方向-Agentic%20RL-7C3AED?style=flat-square" alt="Agentic RL" />
</p>

## 关于我

你好，我是**钱柯彤**。我关注如何让大模型智能体在可验证的环境中，通过与工具和状态交互，学习更可靠的决策策略。我的工作围绕 **Agentic Reinforcement Learning（智能体强化学习）**、多轮工具调用、后训练与严格评测展开，也尤其关注那些会让实验结果“看起来有效、实际不可复现”的问题，例如策略捷径、组内奖励零方差、模式塌缩和数据泄漏。

相比只追求单次分数，我更喜欢从失败现象出发建立可检验假设，通过受控探针定位根因，再用离线轨迹重放和多 Seed 统计验证改进是否真实存在。

## 研究兴趣

- **Agentic Reinforcement Learning**：面向工具调用大模型智能体的多轮策略优化、稀疏奖励、探索机制与训练稳定性
- **可验证智能体环境**：具有真实状态、可执行工具、策略约束和独立终态检查的任务环境
- **大模型后训练与诊断**：SFT、LoRA / QLoRA、GRPO、组内方差分析、策略捷径检测与模式塌缩定位
- **可靠的智能体评测**：离线轨迹重放、防数据泄漏划分、多 Seed 复验与配对统计分析

## 教育经历

**2027.09 — 2030.06**  
**中国科学技术大学** · 信息科学技术学院  
电子信息（专业型硕士）

**2023.09 — 2027.06**  
**东华大学（211）** · 信息与智能科学学院  
通信工程（学士） · GPA **4.57 / 5.00** · 专业排名 **2 / 96**

## 精选项目

### [可验证 Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)

用于研究多轮工具调用智能体的有状态 SQLite 环境与严格后训练框架。项目覆盖 5 类零售任务和 10 个可执行工具，独立检查数据库终态、策略合规、目标订单与理由码；所有轨迹均可离线重放审计。最终的稀疏奖励 GRPO 配置在全新盲测集上取得双 Seed **+25.8 pp** 与 **+19.2 pp** 的严格成功率增益。

`Python` `SQLite` `TRL` `GRPO` `Agent 评测`

### [执行反馈代码修复研究](https://github.com/Devilsssssss/execution-feedback-code-repair)

研究执行反馈能否为小模型代码修复带来稳定、可复现的真实增益。项目基于真实错误和 AST 合成错误构建 1,241 条等规模受控数据，在 Docker / Bubblewrap 沙箱中隔离公开与隐藏测试，并使用配对 Bootstrap、置换检验和 McNemar 检验评估结果边界。

`Qwen2.5-Coder` `QLoRA` `Docker` `HumanEvalFix`

## 技术栈

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&perline=8" alt="Python、PyTorch、SQLite、Docker、Git、GitHub、Linux 和 VS Code" />
</p>

**模型与后训练** · Transformers · PEFT · TRL · SFT · LoRA / QLoRA · GRPO  
**智能体系统** · 工具调用 · 可验证奖励 · 有状态环境 · 离线轨迹重放  
**评测与工程** · OpenAI 兼容 API · 多 Seed 统计 · GitHub Actions CI

## GitHub 动态

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Devilsssssss&show_icons=true&hide_border=true&rank_icon=github&theme=transparent&title_color=2563EB&icon_color=7C3AED&text_color=64748B&locale=cn" alt="钱柯彤的 GitHub 数据" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Devilsssssss&layout=compact&hide_border=true&theme=transparent&title_color=2563EB&text_color=64748B&locale=cn" alt="常用编程语言" />
</div>

---

<p align="center"><em>构建可审计的环境，训练增益可复现的智能体。</em></p>

