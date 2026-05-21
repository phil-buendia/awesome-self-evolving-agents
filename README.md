# Awesome Self-Evolving Agents

[中文版本](README.zh-CN.md)

A technical map of **Self-Evolving Agents / Self-Improving Agents**: agents that turn experience, feedback, memory, tools, skills, workflows, environments, and evaluation signals into reusable improvements.

![Self-Evolving Agent Technical Map](assets/self-evolving-agent-map.svg)

## Scope

This repository focuses on agent-level self-evolution. It includes parameter updates when they are part of an agent improvement loop, but the main emphasis is on systems that improve through interaction, memory, skills, tools, workflows, evaluation, and deployment feedback.

A system belongs here if its experience can be distilled into future behavior through at least one persistent update:

- model parameters
- reasoning strategy
- long-term memory
- skill library
- tool library
- workflow or agent architecture
- reward, verifier, or benchmark
- environment or task distribution

Ordinary prompt chaining, one-off tool use, or repeated sampling without persistent improvement is treated as related work rather than the core topic.

## Core Loop

```text
Experience -> Feedback -> Evaluation -> Distillation -> Update -> Reuse
```

The central question is not simply whether an agent performs better after more compute. The stronger question is:

> What changes inside or around the agent, and can that change improve future tasks?

## Technical Taxonomy

| Layer | Direction | What Evolves | Typical Mechanisms |
| --- | --- | --- | --- |
| Agent-internal | Parameter evolution | model weights | self-training, RL self-improvement, self-play, challenger-solver |
| Agent-internal | Test-time reasoning evolution | reasoning trajectory | reflection, search, MCTS, ToT, LATS, test-time scaling |
| Agent-internal | Memory evolution | long-term experience | failure memory, reasoning memory, consolidation, pruning |
| Agent-internal | Skill evolution | reusable capabilities | skill discovery, procedural memory, API synthesis |
| Agent-internal | Tool evolution | executable capabilities | tool creation, repair, selection, composition |
| Agent-internal | Workflow / architecture evolution | agent pipeline | prompt evolution, workflow search, router and role optimization |
| Feedback loop | Data evolution | tasks and training cases | synthetic data, hard-case mining, curriculum generation |
| Feedback loop | Reward / verifier evolution | feedback mechanism | LLM-as-judge, rubric evolution, process reward, unit tests |
| Feedback loop | Benchmark evolution | evaluation distribution | dynamic benchmarks, adversarial tasks, reproduce-to-verify |
| System-level | Environment evolution | task environment | environment generation, self-play environment, tool ecosystem |
| System-level | Multi-agent evolution | agent population | debate, critic-actor, teacher-student, challenger-solver |
| System-level | Production evolution | deployed agent loop | logs, evals, attribution, memory/tool/model updates, A/B tests |
| Safety | Safe self-evolution | boundaries and controls | sandboxing, audit, rollback, drift detection, human oversight |

## Paper Map

The detailed paper map is in [docs/taxonomy.md](docs/taxonomy.md). Each direction is organized as:

- definition
- technical mechanisms
- classic papers
- recent papers
- why the direction matters

## Recommended Reading Path

1. Start with reflection and memory: Reflexion, Self-Refine, ExpeL, Voyager.
2. Move to test-time search and skill/tool evolution: Tree of Thoughts, LATS, Toolformer, CREATOR, SkillWeaver.
3. Study stronger feedback loops: STaR, Self-Rewarding LM, DeepSeek-R1, Absolute Zero, R-Zero.
4. Study system-level evolution: AFlow, ADAS, Darwin Godel Machine, AlphaEvolve, environment generation, multi-agent co-evolution.
5. Finally, study safety: reward hacking, memory pollution, benchmark overfitting, recursive self-modification risk.

## Open Problems

- How do we distinguish real self-improvement from more sampling or benchmark overfitting?
- How should agents decide which memories, skills, tools, or workflows deserve to persist?
- How can reward models, rubrics, and verifiers evolve without becoming exploitable?
- How can self-evolving agents improve in production while preserving auditability and rollback?
- How do we safely constrain agents that can modify tools, code, workflows, or their own execution environment?
