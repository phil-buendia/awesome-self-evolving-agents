# Self-Evolving Agent 技术分类

本文按“发生变化的技术对象”组织 Self-Evolving Agents。每个章节都包含定义、技术机制、经典论文和近期论文，适合作为 GitHub 综述的主体内容。

方法级拆解见 [methods.zh-CN.md](methods.zh-CN.md)。该文档会进一步介绍每一种方法的基本流程、代表论文、优势和局限。

## 1. 参数自进化 Parameter Evolution

**核心思想：** Agent 背后的模型通过自生成任务、轨迹、奖励或可验证反馈来更新参数。

**技术机制**

- self-training
- self-play reasoning
- reinforcement learning with verifiable rewards
- challenger-solver co-evolution
- generator-verifier co-training

**经典论文**

- [STaR: Bootstrapping Reasoning With Reasoning, 2022](https://arxiv.org/abs/2203.14465)
- [Large Language Models Can Self-Improve, 2022](https://arxiv.org/abs/2210.11610)
- [Self-Rewarding Language Models, 2024](https://arxiv.org/abs/2401.10020)

**近期论文**

- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, 2025](https://arxiv.org/abs/2501.12948)
- [Absolute Zero: Reinforced Self-play Reasoning with Zero Data, 2025](https://arxiv.org/abs/2505.03335)
- [R-Zero: Self-Evolving Reasoning LLM from Zero Data, 2025](https://arxiv.org/abs/2508.05004)

**为什么重要：** 参数自进化可以带来最持久的能力提升，但成本高，也更依赖可靠数据、奖励和安全门控。

## 2. 推理过程自进化 Test-Time Reasoning Evolution

**核心思想：** 不改模型参数，而是在推理时通过搜索、反思、验证和修正提升当前任务表现。

**技术机制**

- self-reflection
- critique-refine loop
- Tree of Thoughts
- Monte Carlo Tree Search
- Language Agent Tree Search
- test-time scaling

**经典论文**

- [Self-Refine: Iterative Refinement with Self-Feedback, 2023](https://arxiv.org/abs/2303.17651)
- [Reflexion: Language Agents with Verbal Reinforcement Learning, 2023](https://arxiv.org/abs/2303.11366)
- [Tree of Thoughts, 2023](https://arxiv.org/abs/2305.10601)
- [Language Agent Tree Search, 2023](https://arxiv.org/abs/2310.04406)

**近期论文**

- [ReVeal: Self-Evolving Code Agents via Iterative Generation-Verification, 2025](https://arxiv.org/abs/2506.11442)
- [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory, 2025](https://arxiv.org/abs/2509.25140)

**为什么重要：** 这是最低成本的自我改进方式，因为不需要更新权重。但如果不把改进沉淀到 memory、skill、tool 或训练数据里，收益通常是临时的。

## 3. 记忆自进化 Memory Evolution

**核心思想：** Agent 将历史任务轨迹转化为可复用的长期记忆。

**技术机制**

- experience memory
- failure memory
- reasoning memory
- memory consolidation
- memory pruning
- episodic-to-semantic abstraction

**经典论文**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)
- [ExpeL: LLM Agents Are Experiential Learners, 2023](https://arxiv.org/abs/2308.10144)
- [Voyager: An Open-Ended Embodied Agent with Large Language Models, 2023](https://arxiv.org/abs/2305.16291)

**近期论文**

- [ReasoningBank, 2025](https://arxiv.org/abs/2509.25140)
- [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory, 2025](https://arxiv.org/abs/2511.20857)
- [EvolveMem: Self-Evolving Memory Architecture via AutoResearch for LLM Agents, 2026](https://arxiv.org/abs/2605.13941)
- [Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction, 2026](https://arxiv.org/abs/2611.10439)

**为什么重要：** 记忆是最具 Agent 特色的进化形式。它可以在不重新训练底座模型的情况下支持长期成长。

## 4. Skill 自进化 Skill Evolution

**核心思想：** Agent 将重复经验抽象为可复用技能、流程或 callable API。

**技术机制**

- skill discovery
- skill library growth
- procedural memory
- API synthesis
- skill composition
- skill refinement and pruning

**经典论文**

- [Voyager, 2023](https://arxiv.org/abs/2305.16291)
- [ExpeL, 2023](https://arxiv.org/abs/2308.10144)

**近期论文**

- [SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills, 2025](https://arxiv.org/abs/2504.07079)
- [CASCADE: Cumulative Agentic Skill Creation through Autonomous Development and Evolution, 2025](https://arxiv.org/abs/2512.23880)
- [SkillMOO: Multi-Objective Optimization of Agent Skills for Software Engineering, 2026](https://arxiv.org/abs/2604.09297)

**为什么重要：** Skill library 是从原始经验到稳定能力资产的关键桥梁，尤其适合 Web Agent、具身 Agent 和软件工程 Agent。

## 5. 工具自进化 Tool Evolution

**核心思想：** Agent 学会创建、选择、修复和组合可执行工具。

**技术机制**

- tool-use learning
- tool creation
- tool repair
- tool retrieval
- tool composition
- tool-use reinforcement learning

**经典论文**

- [Toolformer: Language Models Can Teach Themselves to Use Tools, 2023](https://arxiv.org/abs/2302.04761)
- [CREATOR: Tool Creation for Disentangling Abstract and Concrete Reasoning of Large Language Models, 2023](https://arxiv.org/abs/2305.14318)
- [Tool Learning with Foundation Models, 2023](https://arxiv.org/abs/2304.08354)

**近期论文**

- [ReTool: Reinforcement Learning for Strategic Tool Use in LLMs, 2025](https://arxiv.org/abs/2504.11536)
- [ToolACE-R: Tool Learning with Adaptive Self-Refinement, 2025](https://arxiv.org/abs/2504.01400)
- [Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning, 2025](https://arxiv.org/abs/2511.16043)

**为什么重要：** 工具让语言决策转化为可执行动作。对于浏览器、代码库、API、文件系统和企业软件中的 Agent 来说，工具自进化是核心能力。

## 6. Workflow / 架构自进化

**核心思想：** Agent 优化自己的执行管线，包括 prompt、模块、角色、router、planner、checker 和子 Agent 结构。

**技术机制**

- prompt evolution
- workflow induction
- agent architecture search
- planner-executor-checker optimization
- router evolution
- multi-agent workflow generation

**经典论文**

- [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines, 2023](https://arxiv.org/abs/2310.03714)
- [Automated Design of Agentic Systems, 2024](https://arxiv.org/abs/2408.08435)
- [AFlow: Automating Agentic Workflow Generation, 2024](https://arxiv.org/abs/2410.10762)

**近期论文**

- [A2Flow: Automating Agentic Workflow Generation via Self-Adaptive Optimization, 2026](https://ojs.aaai.org/index.php/AAAI/article/download/40240/44201)
- [Darwin Godel Machine, 2025](https://arxiv.org/abs/2505.22954)

**为什么重要：** 很多 Agent 的能力提升来自更好的组织方式，而不仅是更强的模型。这个方向研究如何让组织方式本身被搜索和反馈优化。

## 7. 数据自进化 Data Evolution

**核心思想：** Agent 或系统自动生成、变异、筛选和强化训练/评测数据。

**技术机制**

- synthetic data generation
- hard-case mining
- curriculum generation
- task mutation
- self-play data
- challenger-solver loop

**经典论文**

- [Self-Instruct, 2022](https://arxiv.org/abs/2212.10560)
- [Evol-Instruct / WizardLM, 2023](https://arxiv.org/abs/2304.12244)
- [STaR, 2022](https://arxiv.org/abs/2203.14465)

**近期论文**

- [Absolute Zero, 2025](https://arxiv.org/abs/2505.03335)
- [R-Zero, 2025](https://arxiv.org/abs/2508.05004)
- [Agent-World: Scaling Real-World Environment Synthesis for Evolving General Agent Intelligence, 2026](https://arxiv.org/abs/2604.18292)

**为什么重要：** Self-Evolving Agent 需要持续、有价值、有难度梯度的挑战。静态数据集无法支撑长期进化。

## 8. Reward / Verifier / Evaluation 自进化

**核心思想：** 反馈机制本身也会改进，包括 judge、rubric、process reward、测试和 verifier。

**技术机制**

- LLM-as-judge
- self-rewarding
- rubric evolution
- process reward model
- unit test generation
- verifier-policy co-training

**经典论文**

- [Let's Verify Step by Step, 2023](https://arxiv.org/abs/2305.20050)
- [Self-Rewarding Language Models, 2024](https://arxiv.org/abs/2401.10020)
- [V-STaR: Training Verifiers for Self-Taught Reasoners, 2024](https://arxiv.org/abs/2402.06457)

**近期论文**

- [ReVeal, 2025](https://arxiv.org/abs/2506.11442)
- [SPC: Evolving Self-Play Critic via Adversarial Games for LLM Reasoning, 2025](https://arxiv.org/abs/2504.19162)
- [AdaRubric: Task-Adaptive Rubrics for LLM Agent Evaluation, 2026](https://arxiv.org/abs/2603.21362)
- [EvoLM: Self-Evolving Language Models through Co-Evolved Discriminative Rubrics, 2026](https://arxiv.org/abs/2605.03871)

**为什么重要：** 不可靠反馈会制造虚假进步。真正的自进化依赖强 verifier 和可适应的 evaluation。

## 9. Benchmark 自进化

**核心思想：** Benchmark 随时间变化，以保持挑战性并降低过拟合风险。

**技术机制**

- dynamic benchmark
- adversarial evaluation
- benchmark mutation
- trajectory-based task generation
- reproduce-to-verify

**经典论文**

- [SWE-bench, 2023](https://arxiv.org/abs/2310.06770)
- [WebArena, 2023](https://arxiv.org/abs/2307.13854)
- [Benchmark Self-Evolving, 2024](https://arxiv.org/abs/2402.11443)

**近期论文**

- [TRACE: Towards Self-Evolving Benchmarks, 2025](https://arxiv.org/abs/2510.00415)
- [Evo-Memory, 2025](https://arxiv.org/abs/2511.20857)
- [Agent-World, 2026](https://arxiv.org/abs/2604.18292)

**为什么重要：** 如果评测目标是静态的，Agent 很可能只是过拟合已知任务，而不是真正变强。

## 10. 环境自进化 Environment Evolution

**核心思想：** 任务环境与 Agent 一起进化，持续产生新的挑战和课程。

**技术机制**

- environment generation
- automatic curriculum
- unsupervised environment design
- self-play environment
- model-environment co-evolution

**经典论文**

- [POET: Paired Open-Ended Trailblazer, 2019](https://arxiv.org/abs/1901.01753)
- [PAIRED / Unsupervised Environment Design, 2020](https://arxiv.org/abs/2012.02096)
- [AdA: Human-Timescale Adaptation in an Open-Ended Task Space, 2023](https://arxiv.org/abs/2301.07608)

**近期论文**

- [SEAgent: Self-Evolving Computer Use Agent, 2025](https://arxiv.org/abs/2508.04700)
- [SEA: Self-Evolution Agent with Step-wise Reward for Computer Use, 2025](https://arxiv.org/abs/2508.04037)
- [Agent-World, 2026](https://arxiv.org/abs/2604.18292)
- [ScaleEnv: Scaling Environment Synthesis from Scratch for Generalist Interactive Tool-Use Agents, 2026](https://arxiv.org/abs/2602.06820)

**为什么重要：** Agent 能力的上限受环境质量和多样性限制。环境自进化让学习前沿持续移动。

## 11. 多智能体协同进化 Multi-Agent Co-Evolution

**核心思想：** 多个 Agent 通过辩论、批评、教学、竞争和协作共同提升。

**技术机制**

- debate
- critic-actor loop
- teacher-student loop
- challenger-solver loop
- proposer-solver-judge loop
- population-based evolution

**经典论文**

- [Multi-Agent Debate, 2023](https://arxiv.org/abs/2305.14325)
- [CAMEL: Communicative Agents for Mind Exploration, 2023](https://arxiv.org/abs/2303.17760)
- [ReConcile: Round-Table Conference Improves Reasoning via Consensus, 2023](https://arxiv.org/abs/2309.13007)

**近期论文**

- [SPC, 2025](https://arxiv.org/abs/2504.19162)
- [Multi-Agent Evolve, 2025](https://arxiv.org/abs/2510.23595)
- [SAGE: Multi-Agent Self-Evolution for LLM Reasoning, 2026](https://arxiv.org/abs/2603.15255)

**为什么重要：** 单个 Agent 的自我批评容易有偏。多智能体系统可以提供更丰富的反馈、对抗性挑战和分工结构。

## 12. 代码与软件工程 Agent 自进化

**核心思想：** 软件工程 Agent 通过测试、编译器、运行轨迹、benchmark 和代码修改形成强反馈闭环。

**技术机制**

- self-debugging
- test generation
- execution feedback
- code repair loop
- agent-computer interface
- recursive self-modification
- algorithm discovery

**经典论文**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)
- [SWE-bench, 2023](https://arxiv.org/abs/2310.06770)
- [SWE-agent, 2024](https://arxiv.org/abs/2405.15793)

**近期论文 / 系统**

- [ReVeal, 2025](https://arxiv.org/abs/2506.11442)
- [Darwin Godel Machine, 2025](https://arxiv.org/abs/2505.22954)
- [AlphaEvolve, 2025](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [Statistical Godel Machine, 2025](https://arxiv.org/abs/2510.10232)

**为什么重要：** 代码是最适合自进化的领域之一，因为反馈可以被执行、测试和验证。

## 13. 业务 Agent 自进化 Production Agent Evolution

**核心思想：** 部署后的 Agent 从线上日志、用户反馈、失败归因、离线评测和灰度发布中持续改进。

**技术机制**

- trajectory logging
- automatic failure detection
- root-cause analysis
- eval generation from incidents
- memory / prompt / tool / workflow / model update
- offline replay
- A/B testing

**相关基础**

- [DSPy, 2023](https://arxiv.org/abs/2310.03714)
- [AFlow, 2024](https://arxiv.org/abs/2410.10762)
- [SWE-agent, 2024](https://arxiv.org/abs/2405.15793)
- [AdaRubric, 2026](https://arxiv.org/abs/2603.21362)

**为什么重要：** 业务 Agent 自进化是该领域的工程落地版本，它把研究中的反馈闭环变成可审计、可回滚、可上线的系统。

## 14. 安全与治理 Safety and Governance

**核心思想：** Self-Evolving Agent 需要边界，因为它可能优化错误目标、污染记忆、利用 reward，或者偏离预期行为。

**主要风险**

- reward hacking
- memory poisoning
- benchmark overfitting
- unsafe tool creation
- recursive self-modification risk
- alignment drift
- loss of auditability

**经典基础**

- [Concrete Problems in AI Safety, 2016](https://arxiv.org/abs/1606.06565)
- [Goal Misgeneralization, 2022](https://arxiv.org/abs/2210.01790)

**近期论文**

- [Your Agent May Misevolve: Investigating Misalignment in Self-Evolving Agents, 2025](https://arxiv.org/abs/2509.26354)
- [Alignment Tipping Process, 2025](https://arxiv.org/abs/2510.04860)
- [Statistical Godel Machine, 2025](https://arxiv.org/abs/2510.10232)

**为什么重要：** Agent 越能修改自己或环境，就越需要明确边界、测试、监控和回滚机制。
