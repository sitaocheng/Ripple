# <img src="assets/ripple_icon.png" height="36" alt="Ripple icon"> Ripple: Recursive Parametric Improvement by Proposing, Learning and Judging without Supervision

**Paper:** [arXiv:2612.31742](https://arxiv.org/abs/2612.31742) · **Code coming soon.**

Ripple studies how a language agent improves its own weights in a new environment without supervision: no labelled tasks, no given verifier and no stronger teacher.

One base model acts in three co-evolving roles that train each other in rounds:

- **Proposer** writes tasks for the environment.
- **Solver** attempts the tasks and learns from them by reinforcement learning.
- **Judge** rates each episode. It decides (i) whether an episode succeeds, which rewards the proposer for tasks at the capability boundary of the solver, and (ii) which episode makes more progress, which gives the solver a dense reward.

We experiment with Qwen3-4B and Qwen3-8B in four multi-step domains: ALFWorld, ScienceWorld, WebShop and multi-hop search QA.

<p align="center">
  <img src="assets/overview.png" width="100%" alt="Overview of Ripple">
</p>

**(a)** Without supervision, an agent expands its capability boundary over rounds by learning on tasks it proposes itself. Test tasks measure it and are never seen in training. **(b)** The base model initializes the three roles, and each round trains all three with signals from the others. **(c)** Results of Qwen3-4B on seven benchmarks, against training with supervision (GRPO on the full training set, and Search-R1).

## One round

<p align="center">
  <img src="assets/one_round.png" width="100%" alt="One round of Ripple in ALFWorld">
</p>

A running example in ALFWorld. The proposer writes tasks, the solver attempts each task several times, and the judge decides which tasks are learnable. The solver then learns from these tasks with a dense reward from the judge. The judge is trained on the proposed tasks to judge both success and progress, with examples bootstrapped from the previous judge.

## The capability boundary expands across rounds

<p align="center">
  <img src="assets/capability_boundary.png" width="100%" alt="Capability boundary across rounds">
</p>

Qwen3-4B in ALFWorld and 2Wiki. **(a)** Success of each solver on the tasks proposed in each round and on the test set. **(b)** Pass@k on the test set across rounds. **(c)** The region of each solver on a map of real tasks, where nearby tasks have similar descriptions.

## Status

The paper is on [arXiv](https://arxiv.org/abs/2612.31742). The code will be added here soon.
