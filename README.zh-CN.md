# Awesome Self-Evolving Agents 中文版

[English Version](README.md)

本项目整理 **Self-Evolving Agents / Self-Improving Agents** 的技术地图：关注 Agent 如何把经验、反馈、记忆、工具、技能、工作流、环境和评测信号转化为可复用的持续改进。

![Self-Evolving Agent 中文技术地图](assets/self-evolving-agent-map.zh-CN.svg)

## 范围

本仓库聚焦 **Agent 层面的自进化**。参数更新也会纳入讨论，但前提是它属于 Agent 自我改进闭环的一部分。本项目的重点不是泛泛讨论 LLM 训练，而是研究 Agent 如何在任务执行、环境交互和部署过程中持续变强。

如果一个系统的经验可以沉淀为后续任务可复用的更新，它就属于本项目范围：

- 模型参数
- 推理策略
- 长期记忆
- 技能库
- 工具库
- 工作流或 Agent 架构
- Reward、Verifier 或 Benchmark
- 环境或任务分布

普通 prompt chaining、一次性工具调用，或者没有持久改进的 repeated sampling，只作为相关工作，不作为主线。

## 核心闭环

```text
经验 -> 反馈 -> 评估 -> 蒸馏 -> 更新 -> 复用
```

Self-Evolving Agent 的关键问题不是“多跑几次是否更好”，而是：

> Agent 内部或外部到底有什么发生了可复用的变化？这种变化能否提升未来任务？

## 技术分类

| 层级 | 方向 | 进化对象 | 典型机制 |
| --- | --- | --- | --- |
| Agent 内部 | 参数自进化 | 模型权重 | self-training、RL self-improvement、self-play、challenger-solver |
| Agent 内部 | 推理过程自进化 | reasoning trajectory | reflection、search、MCTS、ToT、LATS、test-time scaling |
| Agent 内部 | 记忆自进化 | 长期经验 | failure memory、reasoning memory、consolidation、pruning |
| Agent 内部 | Skill 自进化 | 可复用能力 | skill discovery、procedural memory、API synthesis |
| Agent 内部 | 工具自进化 | 可执行能力 | tool creation、repair、selection、composition |
| Agent 内部 | Workflow / 架构自进化 | Agent pipeline | prompt evolution、workflow search、router / role optimization |
| 反馈闭环 | 数据自进化 | 任务与训练样本 | synthetic data、hard-case mining、curriculum generation |
| 反馈闭环 | Reward / Verifier 自进化 | 反馈机制 | LLM-as-judge、rubric evolution、process reward、unit tests |
| 反馈闭环 | Benchmark 自进化 | 评测分布 | dynamic benchmarks、adversarial tasks、reproduce-to-verify |
| 系统层 | 环境自进化 | 任务环境 | environment generation、self-play environment、tool ecosystem |
| 系统层 | 多智能体自进化 | Agent population | debate、critic-actor、teacher-student、challenger-solver |
| 系统层 | 业务 Agent 自进化 | 线上部署闭环 | logs、evals、attribution、memory/tool/model updates、A/B tests |
| 安全层 | 安全自进化 | 边界与控制 | sandbox、audit、rollback、drift detection、human oversight |

## 论文地图

详细论文地图见 [docs/taxonomy.zh-CN.md](docs/taxonomy.zh-CN.md)。每个方向按以下结构整理：

- 定义
- 技术机制
- 经典论文
- 近期论文
- 该方向为什么重要

更细的方法级介绍见 [docs/methods.zh-CN.md](docs/methods.zh-CN.md)，里面按综述论文的写法拆解了 Self-Training、Reflection、Memory Consolidation、Skill Discovery、Tool Creation、Workflow Search、Dynamic Benchmark、Environment Generation、Multi-Agent Debate、业务闭环和安全治理等具体方法。

## 推荐阅读路径

1. 从反思与记忆开始：Reflexion、Self-Refine、ExpeL、Voyager。
2. 再看 test-time search 与 skill/tool evolution：Tree of Thoughts、LATS、Toolformer、CREATOR、SkillWeaver。
3. 继续看更强的反馈闭环：STaR、Self-Rewarding LM、DeepSeek-R1、Absolute Zero、R-Zero。
4. 然后看系统级进化：AFlow、ADAS、Darwin Godel Machine、AlphaEvolve、环境生成、多智能体协同进化。
5. 最后看安全治理：reward hacking、memory pollution、benchmark overfitting、recursive self-modification risk。

## 开放问题

- 如何区分真正的 self-improvement 和更多采样、benchmark 过拟合？
- Agent 应该如何决定哪些 memory、skill、tool、workflow 值得保留？
- Reward model、rubric、verifier 如何进化，同时不被 Agent 利用？
- 业务场景中如何在保持可审计、可回滚的前提下持续改进 Agent？
- 如果允许 Agent 修改工具、代码、工作流或执行环境，边界应该如何设置？
