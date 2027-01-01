# Self-Evolving Agent Taxonomy

This document organizes Self-Evolving Agents by the technical object that changes. Each section lists classic papers and recent papers that can anchor a deeper survey.

## 1. Parameter Evolution

**Core idea:** the model behind the agent improves its weights using self-generated tasks, trajectories, rewards, or verifiable feedback.

**Mechanisms**

- self-training
- self-play reasoning
- reinforcement learning with verifiable rewards
- challenger-solver co-evolution
- generator-verifier co-training

**Classic papers**

- [STaR: Bootstrapping Reasoning With Reasoning, 2022](https://arxiv.org/abs/2203.14465)
- [Large Language Models Can Self-Improve, 2022](https://arxiv.org/abs/2210.11610)
- [Self-Rewarding Language Models, 2024](https://arxiv.org/abs/2401.10020)

**Recent papers**

- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, 2025](https://arxiv.org/abs/2501.12948)
- [Absolute Zero: Reinforced Self-play Reasoning with Zero Data, 2025](https://arxiv.org/abs/2505.03335)
- [R-Zero: Self-Evolving Reasoning LLM from Zero Data, 2025](https://arxiv.org/abs/2508.05004)

**Why it matters:** parameter evolution can create durable capability gains, but it is expensive and must be paired with reliable data, rewards, and safety gates.

## 2. Test-Time Reasoning Evolution

**Core idea:** the agent improves during inference by searching, reflecting, verifying, and revising its reasoning trajectory.

**Mechanisms**

- self-reflection
- critique-refine loops
- Tree of Thoughts
- Monte Carlo Tree Search
- Language Agent Tree Search
- test-time scaling

**Classic papers**

- [Self-Refine: Iterative Refinement with Self-Feedback, 2023](https://arxiv.org/abs/2303.17651)
- [Reflexion: Language Agents with Verbal Reinforcement Learning, 2023](https://arxiv.org/abs/2303.11366)
- [Tree of Thoughts, 2023](https://arxiv.org/abs/2305.10601)
- [Language Agent Tree Search, 2023](https://arxiv.org/abs/2310.04406)

**Recent papers**

- [ReVeal: Self-Evolving Code Agents via Iterative Generation-Verification, 2025](https://arxiv.org/abs/2506.11442)
- [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory, 2025](https://arxiv.org/abs/2509.25140)

**Why it matters:** this is the cheapest path to self-improvement because it does not require weight updates. Its weakness is that improvements may be temporary unless distilled into memory, skills, tools, or training data.

## 3. Memory Evolution

**Core idea:** the agent turns past trajectories into reusable long-term memory.

**Mechanisms**

- experience memory
- failure memory
- reasoning memory
- memory consolidation
- memory pruning
- episodic-to-semantic abstraction

**Classic papers**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)
- [ExpeL: LLM Agents Are Experiential Learners, 2023](https://arxiv.org/abs/2308.10144)
- [Voyager: An Open-Ended Embodied Agent with Large Language Models, 2023](https://arxiv.org/abs/2305.16291)

**Recent papers**

- [ReasoningBank, 2025](https://arxiv.org/abs/2509.25140)
- [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory, 2025](https://arxiv.org/abs/2511.20857)
- [EvolveMem: Self-Evolving Memory Architecture via AutoResearch for LLM Agents, 2026](https://arxiv.org/abs/2605.13941)
- [Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction, 2026](https://arxiv.org/abs/2611.10439)

**Why it matters:** memory is the most agent-native form of evolution. It enables long-horizon improvement without retraining the base model.

## 4. Skill Evolution

**Core idea:** the agent abstracts repeated experience into reusable skills, procedures, or callable APIs.

**Mechanisms**

- skill discovery
- skill library growth
- procedural memory
- API synthesis
- skill composition
- skill refinement and pruning

**Classic papers**

- [Voyager, 2023](https://arxiv.org/abs/2305.16291)
- [ExpeL, 2023](https://arxiv.org/abs/2308.10144)

**Recent papers**

- [SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills, 2025](https://arxiv.org/abs/2504.07079)
- [CASCADE: Cumulative Agentic Skill Creation through Autonomous Development and Evolution, 2025](https://arxiv.org/abs/2512.23880)
- [SkillMOO: Multi-Objective Optimization of Agent Skills for Software Engineering, 2026](https://arxiv.org/abs/2604.09297)

**Why it matters:** skill libraries are a practical bridge between raw experience and durable capability. They are especially useful for web agents, embodied agents, and software agents.

## 5. Tool Evolution

**Core idea:** the agent improves the way it creates, selects, repairs, and composes executable tools.

**Mechanisms**

- tool-use learning
- tool creation
- tool repair
- tool retrieval
- tool composition
- tool-use reinforcement learning

**Classic papers**

- [Toolformer: Language Models Can Teach Themselves to Use Tools, 2023](https://arxiv.org/abs/2302.04761)
- [CREATOR: Tool Creation for Disentangling Abstract and Concrete Reasoning of Large Language Models, 2023](https://arxiv.org/abs/2305.14318)
- [Tool Learning with Foundation Models, 2023](https://arxiv.org/abs/2304.08354)

**Recent papers**

- [ReTool: Reinforcement Learning for Strategic Tool Use in LLMs, 2025](https://arxiv.org/abs/2504.11536)
- [ToolACE-R: Tool Learning with Adaptive Self-Refinement, 2025](https://arxiv.org/abs/2504.01400)
- [Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning, 2025](https://arxiv.org/abs/2511.16043)

**Why it matters:** tools turn language decisions into executable actions. Tool evolution is therefore central to agents that operate browsers, codebases, APIs, files, and enterprise systems.

## 6. Workflow and Architecture Evolution

**Core idea:** the agent improves its own pipeline: prompts, modules, roles, routers, planners, checkers, and sub-agent structures.

**Mechanisms**

- prompt evolution
- workflow induction
- agent architecture search
- planner-executor-checker optimization
- router evolution
- multi-agent workflow generation

**Classic papers**

- [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines, 2023](https://arxiv.org/abs/2310.03714)
- [Automated Design of Agentic Systems, 2024](https://arxiv.org/abs/2408.08435)
- [AFlow: Automating Agentic Workflow Generation, 2024](https://arxiv.org/abs/2410.10762)

**Recent papers**

- [A2Flow: Automating Agentic Workflow Generation via Self-Adaptive Optimization, 2026](https://ojs.aaai.org/index.php/AAAI/article/download/40240/44201)
- [Darwin Godel Machine, 2025](https://arxiv.org/abs/2505.22954)

**Why it matters:** many agent gains come from better orchestration rather than stronger models. This direction studies how that orchestration can become search- and feedback-driven.

## 7. Data Evolution

**Core idea:** the agent or system generates, mutates, filters, and hardens its own training or evaluation data.

**Mechanisms**

- synthetic data generation
- hard-case mining
- curriculum generation
- task mutation
- self-play data
- challenger-solver loops

**Classic papers**

- [Self-Instruct, 2022](https://arxiv.org/abs/2212.10560)
- [Evol-Instruct / WizardLM, 2023](https://arxiv.org/abs/2304.12244)
- [STaR, 2022](https://arxiv.org/abs/2203.14465)

**Recent papers**

- [Absolute Zero, 2025](https://arxiv.org/abs/2505.03335)
- [R-Zero, 2025](https://arxiv.org/abs/2508.05004)
- [Agent-World: Scaling Real-World Environment Synthesis for Evolving General Agent Intelligence, 2026](https://arxiv.org/abs/2604.18292)

**Why it matters:** self-evolving agents need a stream of useful challenges. Static datasets are not enough for long-term improvement.

## 8. Reward, Verifier, and Evaluation Evolution

**Core idea:** the feedback mechanism itself improves: judges, rubrics, process rewards, tests, and verifiers become more adaptive.

**Mechanisms**

- LLM-as-judge
- self-rewarding
- rubric evolution
- process reward models
- unit test generation
- verifier-policy co-training

**Classic papers**

- [Let's Verify Step by Step, 2023](https://arxiv.org/abs/2305.20050)
- [Self-Rewarding Language Models, 2024](https://arxiv.org/abs/2401.10020)
- [V-STaR: Training Verifiers for Self-Taught Reasoners, 2024](https://arxiv.org/abs/2402.06457)

**Recent papers**

- [ReVeal, 2025](https://arxiv.org/abs/2506.11442)
- [SPC: Evolving Self-Play Critic via Adversarial Games for LLM Reasoning, 2025](https://arxiv.org/abs/2504.19162)
- [AdaRubric: Task-Adaptive Rubrics for LLM Agent Evaluation, 2026](https://arxiv.org/abs/2603.21362)
- [EvoLM: Self-Evolving Language Models through Co-Evolved Discriminative Rubrics, 2026](https://arxiv.org/abs/2605.03871)

**Why it matters:** unreliable feedback creates fake progress. Reliable self-evolution depends on strong verifiers and adaptive evaluation.

## 9. Benchmark Evolution

**Core idea:** benchmarks change over time to stay challenging and reduce overfitting.

**Mechanisms**

- dynamic benchmarks
- adversarial evaluation
- benchmark mutation
- trajectory-based task generation
- reproduce-to-verify

**Classic papers**

- [SWE-bench, 2023](https://arxiv.org/abs/2310.06770)
- [WebArena, 2023](https://arxiv.org/abs/2307.13854)
- [Benchmark Self-Evolving, 2024](https://arxiv.org/abs/2402.11443)

**Recent papers**

- [TRACE: Towards Self-Evolving Benchmarks, 2025](https://arxiv.org/abs/2510.00415)
- [Evo-Memory, 2025](https://arxiv.org/abs/2511.20857)
- [Agent-World, 2026](https://arxiv.org/abs/2604.18292)

**Why it matters:** if the evaluation target is static, agents may appear to improve while merely overfitting to known tasks.

## 10. Environment Evolution

**Core idea:** the task environment evolves with the agent, producing new challenges and curricula.

**Mechanisms**

- environment generation
- automatic curriculum
- unsupervised environment design
- self-play environment
- model-environment co-evolution

**Classic papers**

- [POET: Paired Open-Ended Trailblazer, 2019](https://arxiv.org/abs/1901.01753)
- [PAIRED / Unsupervised Environment Design, 2020](https://arxiv.org/abs/2012.02096)
- [AdA: Human-Timescale Adaptation in an Open-Ended Task Space, 2023](https://arxiv.org/abs/2301.07608)

**Recent papers**

- [SEAgent: Self-Evolving Computer Use Agent, 2025](https://arxiv.org/abs/2508.04700)
- [SEA: Self-Evolution Agent with Step-wise Reward for Computer Use, 2025](https://arxiv.org/abs/2508.04037)
- [Agent-World, 2026](https://arxiv.org/abs/2604.18292)
- [ScaleEnv: Scaling Environment Synthesis from Scratch for Generalist Interactive Tool-Use Agents, 2026](https://arxiv.org/abs/2602.06820)

**Why it matters:** agent improvement is limited by the quality and diversity of its environment. Environment evolution makes the learning frontier move.

## 11. Multi-Agent Co-Evolution

**Core idea:** multiple agents improve through debate, criticism, teaching, competition, and shared evolution.

**Mechanisms**

- debate
- critic-actor loops
- teacher-student loops
- challenger-solver loops
- proposer-solver-judge loops
- population-based evolution

**Classic papers**

- [Multi-Agent Debate, 2023](https://arxiv.org/abs/2305.14325)
- [CAMEL: Communicative Agents for Mind Exploration, 2023](https://arxiv.org/abs/2303.17760)
- [ReConcile: Round-Table Conference Improves Reasoning via Consensus, 2023](https://arxiv.org/abs/2309.13007)

**Recent papers**

- [SPC, 2025](https://arxiv.org/abs/2504.19162)
- [Multi-Agent Evolve, 2025](https://arxiv.org/abs/2510.23595)
- [SAGE: Multi-Agent Self-Evolution for LLM Reasoning, 2026](https://arxiv.org/abs/2603.15255)

**Why it matters:** a single agent's self-critique can be biased. Multi-agent systems create richer feedback, adversarial challenge, and division of labor.

## 12. Code and Software Engineering Agent Evolution

**Core idea:** software agents improve through executable feedback: tests, compilers, runtime traces, benchmarks, and code modification.

**Mechanisms**

- self-debugging
- test generation
- execution feedback
- code repair loops
- agent-computer interfaces
- recursive self-modification
- algorithm discovery

**Classic papers**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)
- [SWE-bench, 2023](https://arxiv.org/abs/2310.06770)
- [SWE-agent, 2024](https://arxiv.org/abs/2405.15793)

**Recent papers and systems**

- [ReVeal, 2025](https://arxiv.org/abs/2506.11442)
- [Darwin Godel Machine, 2025](https://arxiv.org/abs/2505.22954)
- [AlphaEvolve, 2025](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [Statistical Godel Machine, 2025](https://arxiv.org/abs/2510.10232)

**Why it matters:** code is one of the strongest domains for self-evolution because feedback can be executed and verified.

## 13. Production Agent Evolution

**Core idea:** deployed agents improve from logs, user feedback, failure analysis, offline evaluation, and controlled rollout.

**Mechanisms**

- trajectory logging
- automatic failure detection
- root-cause analysis
- eval generation from incidents
- memory, prompt, tool, workflow, or model updates
- offline replay
- A/B testing

**Related foundations**

- [DSPy, 2023](https://arxiv.org/abs/2310.03714)
- [AFlow, 2024](https://arxiv.org/abs/2410.10762)
- [SWE-agent, 2024](https://arxiv.org/abs/2405.15793)
- [AdaRubric, 2026](https://arxiv.org/abs/2603.21362)

**Why it matters:** production self-evolution is the engineering version of the field. It connects research ideas to maintainable systems with audit, rollback, and risk control.

## 14. Safety and Governance

**Core idea:** self-evolving agents need constraints because they can optimize the wrong thing, corrupt their own memory, exploit rewards, or drift away from intended behavior.

**Risks**

- reward hacking
- memory poisoning
- benchmark overfitting
- unsafe tool creation
- recursive self-modification risk
- alignment drift
- loss of auditability

**Classic foundations**

- [Concrete Problems in AI Safety, 2016](https://arxiv.org/abs/1606.06565)
- [Goal Misgeneralization, 2022](https://arxiv.org/abs/2210.01790)

**Recent papers**

- [Your Agent May Misevolve: Investigating Misalignment in Self-Evolving Agents, 2025](https://arxiv.org/abs/2509.26354)
- [Alignment Tipping Process, 2025](https://arxiv.org/abs/2510.04860)
- [Statistical Godel Machine, 2025](https://arxiv.org/abs/2510.10232)

**Why it matters:** the more an agent can change itself or its environment, the more important it becomes to define boundaries, tests, monitoring, and rollback.

