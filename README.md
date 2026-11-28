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

<p align="center">
  <img src="https://img.shields.io/badge/Agentic%20RL-7C3AED?style=for-the-badge&logo=probot&logoColor=white" alt="Agentic Reinforcement Learning" />
  <img src="https://img.shields.io/badge/Tool--Using%20Agents-2563EB?style=for-the-badge&logo=robotframework&logoColor=white" alt="Tool-Using Agents" />
  <img src="https://img.shields.io/badge/Verifiable%20Environments-0F766E?style=for-the-badge&logo=sqlite&logoColor=white" alt="Verifiable Environments" />
  <img src="https://img.shields.io/badge/LLM%20Post--Training-4F46E5?style=for-the-badge&logo=huggingface&logoColor=white" alt="LLM Post-Training" />
</p>

- **Agentic Reinforcement Learning** — multi-turn policy optimization, sparse rewards, exploration, and training stability for tool-using LLM agents
- **Verifiable Agent Environments** — stateful tasks with executable tools, policy constraints, and independently checked outcomes
- **Post-Training Diagnostics** — SFT, LoRA / QLoRA, GRPO, reward-variance analysis, shortcut detection, and mode-collapse diagnosis
- **Reliable Agent Evaluation** — offline trajectory replay, leakage-resistant splits, multi-seed experiments, and paired statistics

## Education

**2027.09 — 2030.06**  
**University of Science and Technology of China** · School of Information Science and Technology  
M.Eng. in Electronic Information

**2023.09 — 2027.06**  
**Donghua University (211)** · College of Information and Intelligent Science  
B.Eng. in Communication Engineering · GPA **4.57 / 5.00** · Rank **2 / 96**

## Selected Projects

### [Verifiable Tool-Agent RL](https://github.com/Devilsssssss/verifiable-tool-agent-rl)

<p>
  <a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml"><img src="https://github.com/Devilsssssss/verifiable-tool-agent-rl/actions/workflows/test.yml/badge.svg" alt="Test status" /></a>
  <img src="https://img.shields.io/badge/tests-108%20passed-0F766E?style=flat-square&logo=pytest&logoColor=white" alt="108 tests passed" />
  <img src="https://img.shields.io/badge/offline%20replay-120%2F120-2563EB?style=flat-square&logo=sqlite&logoColor=white" alt="120 of 120 offline replays verified" />
  <img src="https://img.shields.io/badge/GRPO%20gain-%2B25.8%20pp-7C3AED?style=flat-square" alt="GRPO gain plus 25.8 percentage points" />
  <a href="https://github.com/Devilsssssss/verifiable-tool-agent-rl/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Devilsssssss/verifiable-tool-agent-rl?style=flat-square&color=64748B" alt="MIT License" /></a>
</p>

A stateful SQLite environment and strict post-training harness for studying multi-turn tool-use agents. It combines 10 executable tools across 5 retail task families with independent checks for terminal state, policy compliance, target inspection, and reason codes. Every rollout supports offline replay, and the final sparse-reward GRPO setup produced dual-seed gains of **+25.8 pp** and **+19.2 pp** on a fresh blind set.

### [Execution-Feedback Code Repair](https://github.com/Devilsssssss/execution-feedback-code-repair)

<p>
  <a href="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml"><img src="https://github.com/Devilsssssss/execution-feedback-code-repair/actions/workflows/ci.yml/badge.svg" alt="CI status" /></a>
  <img src="https://img.shields.io/badge/controlled%20data-1%2C241-2563EB?style=flat-square&logo=databricks&logoColor=white" alt="1241 controlled examples" />
  <img src="https://img.shields.io/badge/sandbox-Docker%20%2F%20Bubblewrap-0F766E?style=flat-square&logo=docker&logoColor=white" alt="Docker and Bubblewrap sandbox" />
  <img src="https://img.shields.io/badge/evaluation-HumanEvalFix%20143-7C3AED?style=flat-square" alt="143 HumanEvalFix evaluations" />
</p>

A controlled study of whether execution feedback creates robust gains for small code-repair models. The project builds 1,241 matched examples from real and AST-synthesized errors, isolates public and hidden tests in Docker / Bubblewrap sandboxes, and evaluates results using paired bootstrap, permutation, and McNemar significance tests.

## Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sqlite,docker,git,github,linux,vscode&perline=8" alt="Python, PyTorch, SQLite, Docker, Git, GitHub, Linux, and VS Code" />
</p>

<p>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=111827" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Transformers-2563EB?style=flat-square" alt="Transformers" />
  <img src="https://img.shields.io/badge/PEFT-4F46E5?style=flat-square" alt="PEFT" />
  <img src="https://img.shields.io/badge/TRL-7C3AED?style=flat-square" alt="TRL" />
  <img src="https://img.shields.io/badge/SFT%20%7C%20LoRA%20%7C%20QLoRA-0F766E?style=flat-square" alt="SFT LoRA QLoRA" />
  <img src="https://img.shields.io/badge/GRPO-6D28D9?style=flat-square" alt="GRPO" />
  <img src="https://img.shields.io/badge/OpenAI--compatible%20APIs-111827?style=flat-square&logo=openai&logoColor=white" alt="OpenAI-compatible APIs" />
  <img src="https://img.shields.io/badge/GitHub%20Actions%20CI-2563EB?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions CI" />
</p>

`tool calling` · `verifiable rewards` · `stateful environments` · `offline replay` · `multi-seed statistics`

## GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Devilsssssss&show_icons=true&hide_border=true&rank_icon=github&theme=transparent&title_color=2563EB&icon_color=7C3AED&text_color=64748B" alt="Ketong's GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Devilsssssss&layout=compact&hide_border=true&theme=transparent&title_color=2563EB&text_color=64748B" alt="Ketong's most used languages" />
</div>

---

<p align="center"><em>Build environments that can be audited. Train agents whose gains can be reproduced.</em></p>

