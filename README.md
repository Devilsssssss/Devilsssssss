<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header.svg">
    <img src="./assets/profile-header.svg" width="100%" alt="Ketong Qian — Agentic RL & Verifiable Agents" />
  </picture>
</div>

<p align="center">
  <strong>English</strong> · <a href="./README_zh.md">简体中文</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="mailto:18387417302@163.com">18387417302@163.com</a> · 📍 Shanghai · 🤖 Agentic RL
</p>

---

### 👋 About

Hi, I'm **Ketong Qian**! I study how language-model agents learn to act reliably in verifiable environments. My work connects **agentic reinforcement learning**, multi-turn tool use, post-training, and rigorous evaluation — especially diagnosing the failure modes that make apparent gains unreliable, such as **shortcut learning**, **zero-variance rewards**, **mode collapse**, and **data leakage**.

I enjoy turning failures into testable hypotheses, building controlled probes, and tracing every improvement back to evidence that can be replayed and reproduced. 🔍

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🎓 Education

| Period | Institution | Degree & Highlights |
| :--- | :--- | :--- |
| `2027.09 — 2030.06` | **University of Science and Technology of China (USTC)** | M.Eng. in Electronic Information · *Incoming* |
| `2023.09 — 2027.06` | **Donghua University (211)** | B.Eng. in Communication Engineering · GPA **4.57 / 5.00** · Rank **2 / 96** |

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🔬 Research Interests

- 🎯 **Agentic Reinforcement Learning** — multi-turn policy optimization, sparse rewards, exploration, and training stability for tool-using LLM agents
- 🧩 **Verifiable Agent Environments** — stateful tasks with executable tools, policy constraints, and independently checked outcomes
- 🛠️ **Post-Training Diagnostics** — SFT, LoRA / QLoRA, GRPO, reward-variance analysis, shortcut detection, and mode-collapse diagnosis
- 📏 **Reliable Agent Evaluation** — offline trajectory replay, leakage-resistant splits, multi-seed experiments, and paired statistics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/workflow-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/workflow-sketch.svg">
    <img src="./assets/workflow-sketch.svg" width="100%" alt="Research Workflow: Failure Probe -> Verifiable Env -> Post-Training -> Replay & Stats" />
  </picture>
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 📌 Now

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/now-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/now-sketch.svg">
    <img src="./assets/now-sketch.svg" width="100%" alt="Current focus: Credit Assignment, Diagnostics, and Verifiable Eval" />
  </picture>
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🚀 Selected Projects

| Project | Focus | Verification & Scale | Key Result |
| :--- | :--- | :--- | :--- |
| **[Verifiable Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)** | Multi-turn tool-use RL | `108` unit tests · `120/120` offline replay | **+25.8 pp** / **+19.2 pp** dual-seed GRPO gain |
| **[Execution-Feedback Code Repair](https://github.com/Devilsssssss/execution-feedback-code-repair)** | Code repair post-training | `1,241` controlled examples · Docker / bwrap | Multi-seed replication did not confirm a stable repair-rate gain |

#### 1. [Verifiable Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)
<a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml"><img src="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml/badge.svg" alt="Test status" /></a>
<a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Devilsssssss/verifiable-tool-agent-rl?style=flat-square&color=334155" alt="MIT License" /></a>

- **Environment**: Stateful SQLite environment with **10 executable tools** across **5 retail task families**, independently verifying terminal state, policy compliance, target inspection, and reason codes.
- **Reproducibility**: All **120/120** rollouts pass deterministic offline replay; **108** automated tests guard environment and verifier invariants.
- **Outcome**: Eliminated SFT's first-item shortcut (`+37.5 pp`) and achieved verified dual-seed sparse-reward **GRPO** gains of **+25.8 pp** (`61 → 92/120`, 95% CI `[+18.3, +33.3]`) and **+19.2 pp** (`68 → 91/120`, 95% CI `[+11.7, +26.7]`) on a fresh entity-isolated 120-task blind set.

<details>
<summary>🔍 Architecture Sketch & Key Insight</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/proj-rl-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/proj-rl-sketch.svg">
    <img src="./assets/proj-rl-sketch.svg" width="100%" alt="Verifiable Tool-Agent RL Architecture Sketch" />
  </picture>
</p>

> Rather than relying on surface-level answer matching, every rollout is audited against database state transitions and policy rules. Read the full note in [verifiable-tool-agent-rl-notes.md](./notes/verifiable-tool-agent-rl-notes.md) (中文).

</details>

#### 2. [Execution-Feedback Code Repair](https://github.com/Devilsssssss/execution-feedback-code-repair)
<a href="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml"><img src="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml/badge.svg" alt="CI status" /></a>

- **Study Design**: Controlled investigation of whether execution feedback yields genuine, reproducible gains for small code-repair models.
- **Data & Sandbox**: **1,241** matched examples built from real and AST-synthesized bugs; public and hidden tests strictly isolated via **Docker / Bubblewrap** sandboxes.
- **Evaluation**: Assessed on **HumanEvalFix (143)** with paired bootstrap, permutation, and McNemar significance tests.

<details>
<summary>🔍 Architecture Sketch & Key Insight</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/proj-repair-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/proj-repair-sketch.svg">
    <img src="./assets/proj-repair-sketch.svg" width="100%" alt="Execution-Feedback Code Repair Architecture Sketch" />
  </picture>
</p>

> Isolating public vs. hidden tests in Docker/bwrap and applying paired statistical tests separates genuine repair capability from distribution artifacts. Read the note in [execution-feedback-code-repair-notes.md](./notes/execution-feedback-code-repair-notes.md) (中文).

</details>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 📝 Technical Notes

- 📓 **[从零方差奖励到 +25.8 pp：可验证 Tool-Agent RL 的环境与诊断笔记](./notes/verifiable-tool-agent-rl-notes.md)** — Failure-mode diagnostics, 4-way verifier checks, and offline replay methodology.
- 📓 **[执行反馈真的能稳定提升小模型代码修复吗？受控实验与统计边界](./notes/execution-feedback-code-repair-notes.md)** — Controlled 1,241-sample design, sandbox isolation, and paired significance testing.

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### ⚙️ Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&theme=dark&perline=8" />
    <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&theme=light&perline=8" alt="Python, PyTorch, SQLite, Docker, Git, GitHub, Linux, and VS Code" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tech-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/tech-sketch.svg">
    <img src="./assets/tech-sketch.svg" width="100%" alt="Post-Training & RL and Infra & Rigorous Eval tech stack" />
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
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-sketch-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-sketch.svg">
    <img src="./assets/footer-sketch.svg" width="100%" alt="Build environments that can be audited. Train agents whose gains can be reproduced." />
  </picture>
</p>
