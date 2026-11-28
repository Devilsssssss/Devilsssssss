<div align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/profile-header-mobile.svg">
    <img src="./assets/profile-header.svg" width="100%" alt="Ketong Qian — Agentic Reinforcement Learning and Verifiable AI Agents" />
  </picture>
</div>

<p align="center">
  <strong>English</strong> · <a href="./README_zh.md">简体中文</a>
</p>

<p align="center">
  <a href="mailto:18387417302@163.com"><img src="https://img.shields.io/badge/Email-18387417302%40163.com-2563EB?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Shanghai-0F766E?style=flat-square&logo=googlemaps&logoColor=white" alt="Shanghai" />
  <img src="https://img.shields.io/badge/Research-Agentic%20RL-7C3AED?style=flat-square" alt="Agentic Reinforcement Learning" />
</p>

## About

Hi, I'm **Ketong Qian**. I study how language-model agents can learn to act reliably in verifiable environments. My work connects **agentic reinforcement learning**, multi-turn tool use, post-training, and rigorous evaluation — with particular attention to the failure modes that make an apparent gain unreliable, such as shortcut learning, zero-variance rewards, mode collapse, and data leakage.

I enjoy turning these failures into testable hypotheses, building controlled probes, and tracing each improvement back to evidence that can be replayed and reproduced.

## Research Interests

- **Agentic Reinforcement Learning** — multi-turn policy optimization for tool-using LLM agents, sparse rewards, exploration, and training stability
- **Verifiable Agent Environments** — stateful task environments with executable tools, policy constraints, and independently checked outcomes
- **LLM Post-Training & Diagnostics** — SFT, LoRA / QLoRA, GRPO, reward-variance analysis, shortcut detection, and mode-collapse diagnosis
- **Reliable Agent Evaluation** — offline trajectory replay, leakage-resistant splits, multi-seed experiments, and paired statistical analysis

## Education

**2027.09 — 2030.06**  
**University of Science and Technology of China** · School of Information Science and Technology  
M.Eng. in Electronic Information

**2023.09 — 2027.06**  
**Donghua University (211)** · College of Information and Intelligent Science  
B.Eng. in Communication Engineering · GPA **4.57 / 5.00** · Rank **2 / 96**

## Selected Projects

### [Verifiable Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)

A stateful SQLite environment and strict post-training harness for studying multi-turn tool-use agents. It combines 10 executable tools across 5 retail task families with independent checks for terminal state, policy compliance, target inspection, and reason codes. Every rollout supports offline replay, and the final sparse-reward GRPO setup produced dual-seed gains of **+25.8 pp** and **+19.2 pp** on a fresh blind set.

`Python` `SQLite` `TRL` `GRPO` `Agent Evaluation`

### [Execution-Feedback Code Repair](https://github.com/Devilsssssss/execution-feedback-code-repair)

A controlled study of whether execution feedback creates robust gains for small code-repair models. The project builds 1,241 matched examples from real and AST-synthesized errors, isolates public and hidden tests in Docker / Bubblewrap sandboxes, and evaluates results using paired bootstrap, permutation, and McNemar significance tests.

`Qwen2.5-Coder` `QLoRA` `Docker` `HumanEvalFix`

## Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&perline=8" alt="Python, PyTorch, SQLite, Docker, Git, GitHub, Linux, and VS Code" />
</p>

**Models & Post-Training** · Transformers · PEFT · TRL · SFT · LoRA / QLoRA · GRPO  
**Agent Systems** · tool calling · verifiable rewards · stateful environments · offline replay  
**Evaluation & Engineering** · OpenAI-compatible APIs · multi-seed statistics · GitHub Actions CI

## GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Devilsssssss&show_icons=true&hide_border=true&rank_icon=github&theme=transparent&title_color=2563EB&icon_color=7C3AED&text_color=64748B" alt="Ketong's GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Devilsssssss&layout=compact&hide_border=true&theme=transparent&title_color=2563EB&text_color=64748B" alt="Ketong's most used languages" />
</div>

---

<p align="center"><em>Build environments that can be audited. Train agents whose gains can be reproduced.</em></p>

