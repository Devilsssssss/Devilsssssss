<div align="center">
  <img src="./assets/profile-header-zh.svg" width="100%" alt="钱柯彤 — 可验证智能体与大模型后训练" />
</div>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="mailto:18387417302@163.com"><img src="https://img.shields.io/badge/邮箱-18387417302%40163.com-2563EB?style=flat-square&logo=gmail&logoColor=white" alt="邮箱" /></a>
  <img src="https://img.shields.io/badge/所在地-上海-0F766E?style=flat-square&logo=googlemaps&logoColor=white" alt="上海" />
  <img src="https://img.shields.io/badge/方向-Agent%20后训练-7C3AED?style=flat-square" alt="Agent 后训练" />
</p>

## 你好，我是钱柯彤 👋

我主要研究和开发**可验证的大模型智能体**，关注后训练、工具调用评测、奖励设计与可复现实验。我喜欢从实际失败机制出发——例如策略捷径、组内奖励零方差、模式塌缩或数据泄漏——通过诊断实验找到根因，再将其转化为可验证的性能提升。

- 🎓 **东华大学（211）**通信工程本科生，专业排名 **2 / 96**
- 🚀 已保研拟录取至**中国科学技术大学**电子信息专业型硕士
- 🔬 研究与实践方向包括 **SFT、LoRA / QLoRA、GRPO、多轮工具调用与严格状态评测**
- 💼 求职方向：**Agent / 大模型算法实习生**；Base 上海，可连续实习六个月以上

## 精选项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl">可验证 Tool-Agent RL</a></h3>
      <p>面向多轮工具调用智能体的有状态 SQLite 零售环境与严格后训练框架。</p>
      <ul>
        <li>覆盖 5 类业务族的 10 个可执行工具</li>
        <li>联合验证数据库终态、策略合规、目标检查与理由码</li>
        <li>支持 100% 离线轨迹重放与可复现审计</li>
        <li>双 Seed GRPO 严格成功率分别提升 <strong>+25.8 pp</strong> 与 <strong>+19.2 pp</strong></li>
      </ul>
      <p><code>Python</code> <code>SQLite</code> <code>TRL</code> <code>GRPO</code> <code>评测</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Devilsssssss/execution-feedback-code-repair">执行反馈代码修复研究</a></h3>
      <p>研究执行反馈是否能够为小模型代码修复带来稳定、可复现的真实增益。</p>
      <ul>
        <li>构建 1,241 条受控训练数据</li>
        <li>完成 AST-only 与 Mixed 等分布对照</li>
        <li>使用 Docker / Bubblewrap 进行沙箱评测</li>
        <li>采用配对 Bootstrap、置换检验和 McNemar 检验</li>
      </ul>
      <p><code>Qwen2.5-Coder</code> <code>QLoRA</code> <code>Docker</code> <code>HumanEvalFix</code></p>
    </td>
  </tr>
</table>

## 研究与工程方法

```text
可验证环境  →  严格奖励  →  因果诊断  →  可复现增益
SQLite 状态     稀疏 GRPO     方差探针       配对统计
工具策略         SFT / LoRA    捷径测试       轨迹重放
```

## 技术栈

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&perline=8" alt="Python、PyTorch、SQLite、Docker、Git、GitHub、Linux、VS Code" />
</p>

**大模型与后训练** · Transformers · PEFT · TRL · SFT · LoRA / QLoRA · GRPO  
**评测与工程** · OpenAI 兼容 API · 离线轨迹重放 · 多 Seed 配对统计 · GitHub Actions CI

## GitHub 数据

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Devilsssssss&show_icons=true&hide_border=true&rank_icon=github&theme=transparent&title_color=2563EB&icon_color=7C3AED&text_color=64748B&locale=cn" alt="钱柯彤的 GitHub 数据" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Devilsssssss&layout=compact&hide_border=true&theme=transparent&title_color=2563EB&text_color=64748B&locale=cn" alt="常用编程语言" />
</div>

---

<p align="center"><em>构建可审计的环境，训练增益可复现的智能体。</em></p>

