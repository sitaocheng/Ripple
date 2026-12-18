# Ripple: Recursive Parametric Improvement by Proposing, Learning and Judging without Supervision

**Code coming soon.**

Ripple studies how a language agent improves its own weights in a new environment without supervision: no labelled tasks, no given verifier and no stronger teacher.

One base model acts in three co-evolving roles that train each other in rounds:

- **Proposer** writes tasks for the environment.
- **Solver** attempts the tasks and learns from them by reinforcement learning.
- **Judge** rates each episode. It decides (i) whether an episode succeeds, which rewards the proposer for tasks at the capability boundary of the solver, and (ii) which episode makes more progress, which gives the solver a dense reward.

We experiment with Qwen3-4B and Qwen3-8B in four multi-step domains: ALFWorld, ScienceWorld, WebShop and multi-hop search QA.

## Status

The code and the paper link will be added here soon.
