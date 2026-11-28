<div align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="Ketong Qian — Agentic RL & Verifiable Agents" />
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
  <img src="./assets/workflow-sketch.svg" width="100%" alt="Research Workflow: Failure Probe -> Verifiable Env -> Post-Training -> Replay & Stats" />
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

### 🚀 Selected Projects

| Project | Focus | Verification & Scale | Key Result |
| :--- | :--- | :--- | :--- |
| **[Verifiable Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)** | Multi-turn tool-use RL | `108` unit tests · `120/120` offline replay | **+25.8 pp** / **+19.2 pp** dual-seed GRPO gain |
| **[Execution-Feedback Code Repair](https://github.com/Devilsssssss/execution-feedback-code-repair)** | Code repair post-training | `1,241` controlled examples · Docker / bwrap | Evaluated on **HumanEvalFix (143)** w/ paired stats |

#### 1. [Verifiable Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)
<a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml"><img src="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml/badge.svg" alt="Test status" /></a>
<a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Devilsssssss/verifiable-tool-agent-rl?style=flat-square&color=334155" alt="MIT License" /></a>

- **Environment**: Stateful SQLite environment with **10 executable tools** across **5 retail task families**, independently verifying terminal state, policy compliance, target inspection, and reason codes.
- **Reproducibility**: All **120/120** rollouts pass deterministic offline replay; **108** automated tests guard environment and verifier invariants.
- **Outcome**: Final sparse-reward **GRPO** setup achieved dual-seed gains of **+25.8 pp** and **+19.2 pp** on a fresh blind evaluation set.

#### 2. [Execution-Feedback Code Repair](https://github.com/Devilsssssss/execution-feedback-code-repair)
<a href="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml"><img src="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml/badge.svg" alt="CI status" /></a>

- **Study Design**: Controlled investigation of whether execution feedback yields genuine, reproducible gains for small code-repair models.
- **Data & Sandbox**: **1,241** matched examples built from real and AST-synthesized bugs; public and hidden tests strictly isolated via **Docker / Bubblewrap** sandboxes.
- **Evaluation**: Assessed on **HumanEvalFix (143)** with paired bootstrap, permutation, and McNemar significance tests.

---

### ⚙️ Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&theme=dark&perline=8" />
    <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&theme=light&perline=8" alt="Python, PyTorch, SQLite, Docker, Git, GitHub, Linux, and VS Code" />
  </picture>
</p>

<p align="center">
  <img src="./assets/tech-sketch.svg" width="100%" alt="Post-Training & RL and Infra & Rigorous Eval tech stack" />
</p>

<p align="center"><img src="./assets/divider-sketch.svg" width="100%" alt="" /></p>

<p align="center">
  <img src="./assets/footer-sketch.svg" width="100%" alt="Build environments that can be audited. Train agents whose gains can be reproduced." />
</p>
