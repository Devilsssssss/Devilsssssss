<div align="center">
  <img src="./assets/profile-header-zh.svg" width="100%" alt="钱柯彤 — 智能体强化学习与可验证大模型智能体" />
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

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl">可验证 Tool-Agent RL</a></h3>
      <p>用于研究多轮工具调用智能体的有状态 SQLite 环境与严格后训练框架。</p>
      <ul>
        <li>覆盖 5 类零售任务的 10 个可执行工具</li>
        <li>独立验证数据库终态、策略合规、目标检查与理由码</li>
        <li>支持 100% 离线轨迹重放与可复现审计</li>
        <li>在全新盲测集上实现双 Seed GRPO 增益：<strong>+25.8 pp</strong> 与 <strong>+19.2 pp</strong></li>
      </ul>
      <p><code>Python</code> <code>SQLite</code> <code>TRL</code> <code>GRPO</code> <code>Agent 评测</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Devilsssssss/execution-feedback-code-repair">执行反馈代码修复研究</a></h3>
      <p>研究执行反馈能否为小模型代码修复带来稳定、可复现的真实增益。</p>
      <ul>
        <li>构建 1,241 条真实错误与 AST 合成错误组成的受控数据</li>
        <li>完成 AST-only 与等分布 Mixed 对照</li>
        <li>使用 Docker / Bubblewrap 沙箱隔离与隐藏测试</li>
        <li>采用配对 Bootstrap、置换检验和 McNemar 检验</li>
      </ul>
      <p><code>Qwen2.5-Coder</code> <code>QLoRA</code> <code>Docker</code> <code>HumanEvalFix</code></p>
    </td>
  </tr>
</table>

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

