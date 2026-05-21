# Self-Evolving Agent 方法详解

本文不是简单论文列表，而是按“方法”解释 Self-Evolving Agent 的主要技术路线。每个方法包含：要解决的问题、基本做法、典型流程、代表论文、优势与局限。

## 方法总览

| 大类 | 方法 | 核心变化 |
| --- | --- | --- |
| 参数自进化 | Self-Training | 用自生成样本继续训练模型 |
| 参数自进化 | RL with Verifiable Reward | 用可验证奖励强化推理或行动 |
| 参数自进化 | Self-Play / Challenger-Solver | 生成者和求解者共同进化 |
| 推理自进化 | Self-Reflection | 从失败中生成语言反思 |
| 推理自进化 | Critique-Refine | 生成、批评、修改多轮闭环 |
| 推理自进化 | Tree Search / MCTS | 搜索多条推理路径并选择 |
| 记忆自进化 | Experience Memory | 保存成功/失败轨迹供后续检索 |
| 记忆自进化 | Failure Memory | 专门记录失败原因和规避策略 |
| 记忆自进化 | Memory Consolidation | 将原始经历压缩成抽象规则 |
| Skill 自进化 | Skill Discovery | 从轨迹中发现可复用技能 |
| Skill 自进化 | Procedural Memory | 将经验沉淀为可执行过程 |
| 工具自进化 | Tool Creation | Agent 自己生成工具 |
| 工具自进化 | Tool Selection / Tool RL | 学习何时、如何调用工具 |
| Workflow 自进化 | Prompt / Workflow Search | 搜索更好的 Agent 工作流 |
| Workflow 自进化 | Agent Architecture Search | 自动设计多模块或多 Agent 架构 |
| 数据自进化 | Synthetic Task Evolution | 自动生成更难任务 |
| 数据自进化 | Hard Case Mining | 从失败样本中挖掘训练数据 |
| Reward 自进化 | LLM-as-Judge | 用模型作为评价器 |
| Reward 自进化 | Rubric Evolution | 动态生成和优化评分标准 |
| Verifier 自进化 | Test / Verifier Generation | 自动生成测试或验证器 |
| Benchmark 自进化 | Dynamic Benchmark | 评测集随 Agent 能力变难 |
| 环境自进化 | Environment Generation | 自动生成交互环境和课程 |
| 多智能体自进化 | Debate / Critic-Actor | 多个 Agent 相互批评和修正 |
| 多智能体自进化 | Teacher-Student | 强 Agent 教弱 Agent 或生成训练信号 |
| 业务自进化 | Log-to-Eval-to-Update | 从线上日志生成评测和更新 |
| 安全治理 | Sandbox / Audit / Rollback | 限制、审计和回滚自我修改 |

---

## 1. Self-Training

**解决的问题：** 人工标注数据有限，Agent 需要从自己的输出中构造训练样本。

**基本做法：**

1. Agent 在无标注或弱标注任务上生成答案、推理链或行动轨迹。
2. 系统用规则、答案匹配、执行结果或 judge 过滤样本。
3. 保留高置信样本作为训练数据。
4. 用这些样本继续 SFT、DPO 或 RL。

**代表论文：**

- [STaR, 2022](https://arxiv.org/abs/2203.14465)：生成 rationale，保留能得到正确答案的样本，再迭代训练。
- [Large Language Models Can Self-Improve, 2022](https://arxiv.org/abs/2210.11610)：早期证明 LLM 可从自身生成数据中提升。
- [Self-Rewarding Language Models, 2024](https://arxiv.org/abs/2401.10020)：模型自己生成偏好/奖励信号用于训练。

**优势：** 数据成本低，容易扩展。

**局限：** 容易放大模型已有偏差；如果过滤器弱，会把错误样本也训练进去。

---

## 2. RL with Verifiable Reward

**解决的问题：** 让 Agent 从可验证反馈中学习，而不是依赖主观语言评价。

**基本做法：**

1. 选择有明确验证信号的任务，比如数学答案、代码测试、工具执行结果。
2. Agent 生成解法或行动轨迹。
3. verifier 返回成功/失败、分数或 step-level reward。
4. 用 RL 更新模型或策略。

**代表论文：**

- [DeepSeek-R1, 2025](https://arxiv.org/abs/2501.12948)：通过 RL 激发 reasoning 能力，R1-Zero 是典型例子。
- [Absolute Zero, 2025](https://arxiv.org/abs/2505.03335)：用 code executor 验证自生成任务与答案。
- [ReVeal, 2025](https://arxiv.org/abs/2506.11442)：代码 Agent 中生成能力与验证能力共同提升。

**优势：** 反馈可靠，特别适合数学、代码、工具调用。

**局限：** 可验证任务覆盖有限；Agent 可能学会利用 verifier 的漏洞。

---

## 3. Self-Play / Challenger-Solver

**解决的问题：** 静态任务很快被刷穿，Agent 需要不断遇到能力边界附近的新挑战。

**基本做法：**

1. Challenger 生成任务。
2. Solver 尝试解决任务。
3. 任务难度根据 Solver 表现调整。
4. 成功/失败样本进入训练或记忆系统。
5. Challenger 和 Solver 共同变强。

**代表论文：**

- [Absolute Zero, 2025](https://arxiv.org/abs/2505.03335)：模型自生成可验证 reasoning tasks。
- [R-Zero, 2025](https://arxiv.org/abs/2508.05004)：Challenger 生成接近 Solver 能力边界的任务。
- [POET, 2019](https://arxiv.org/abs/1901.01753)：环境和 agent 解法共同演化的经典开放式系统。

**优势：** 能自动产生 curriculum，适合长期进化。

**局限：** 任务生成器可能生成无意义或不可迁移的题；难度控制很关键。

---

## 4. Self-Reflection

**解决的问题：** Agent 失败后，如果只重试，很容易重复同样错误；需要把失败转化成经验。

**基本做法：**

1. Agent 执行任务并得到失败反馈。
2. Agent 或 critic 总结失败原因。
3. 生成一段自然语言 reflection。
4. 下次尝试时把 reflection 放入上下文或长期记忆。

**代表论文：**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)：把失败转化为 verbal reinforcement signal。
- [ExpeL, 2023](https://arxiv.org/abs/2308.10144)：从成功与失败经验中提炼经验规则。

**优势：** 实现简单，不需要训练模型；适合长任务和交互式任务。

**局限：** 反思可能是错的；如果没有外部验证，容易变成自我合理化。

---

## 5. Critique-Refine

**解决的问题：** 初始答案通常有缺陷，需要显式批评和迭代修改。

**基本做法：**

1. Generator 生成初稿。
2. Critic 找问题并给反馈。
3. Refiner 根据反馈修改。
4. 重复若干轮，直到满足停止条件。

**代表论文：**

- [Self-Refine, 2023](https://arxiv.org/abs/2303.17651)：同一个 LLM 扮演生成、反馈、修改三个角色。
- [Constitutional AI, 2022](https://arxiv.org/abs/2212.08073)：用原则驱动自我批评和修正，对 critique-refine 范式有基础影响。

**优势：** 通用性强，适用于写作、代码、规划、问答。

**局限：** 多轮调用成本高；critic 的质量决定上限。

---

## 6. Tree Search / MCTS

**解决的问题：** 单一路径推理容易早早走错，需要探索多条候选路径。

**基本做法：**

1. 将中间推理步骤看成搜索节点。
2. Agent 扩展多个候选 thought/action。
3. 用 value function、judge、环境反馈或 rollouts 评估节点。
4. 选择更有希望的路径继续搜索。

**代表论文：**

- [Tree of Thoughts, 2023](https://arxiv.org/abs/2305.10601)：把 thought 显式组织成树搜索。
- [Language Agent Tree Search, 2023](https://arxiv.org/abs/2310.04406)：结合 reasoning、acting 和 tree search。

**优势：** 对组合推理和长程任务很有效。

**局限：** 成本高；搜索价值函数不可靠时会浪费大量计算。

---

## 7. Experience Memory

**解决的问题：** Agent 需要记住过去做过什么、哪些有效、哪些无效。

**基本做法：**

1. 记录任务、上下文、行动、工具调用、结果。
2. 将轨迹写入 episodic memory。
3. 后续任务根据相似度检索相关经验。
4. 用检索到的经验影响规划或执行。

**代表论文：**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)
- [ExpeL, 2023](https://arxiv.org/abs/2308.10144)
- [Voyager, 2023](https://arxiv.org/abs/2305.16291)

**优势：** 能支持跨任务积累，是 Agent 自进化的核心基础设施。

**局限：** 记忆太多会噪声化；检索错误会误导 Agent。

---

## 8. Failure Memory

**解决的问题：** 失败案例比成功案例更能暴露 Agent 的能力边界。

**基本做法：**

1. 识别失败轨迹。
2. 归因失败类型，如计划错误、工具错误、事实错误、约束遗漏。
3. 生成避免策略。
4. 在类似任务中优先检索失败记忆。

**代表论文：**

- [Reflexion, 2023](https://arxiv.org/abs/2303.11366)
- [ReasoningBank, 2025](https://arxiv.org/abs/2509.25140)

**优势：** 能快速减少重复错误。

**局限：** 错误归因会制造错误规则；失败记忆需要定期清理。

---

## 9. Memory Consolidation

**解决的问题：** 原始轨迹太长、太碎，不能无限保存；Agent 需要把经历压缩为抽象知识。

**基本做法：**

1. 聚合同类任务轨迹。
2. 提取共同成功策略和失败模式。
3. 将 episode-level memory 压缩为 semantic memory 或 procedural memory。
4. 删除、降权或归档低价值记忆。

**代表论文：**

- [ExpeL, 2023](https://arxiv.org/abs/2308.10144)
- [ReasoningBank, 2025](https://arxiv.org/abs/2509.25140)
- [EvolveMem, 2026](https://arxiv.org/abs/2605.13941)

**优势：** 让长期记忆可扩展、可检索。

**局限：** 过度压缩会丢失上下文；记忆更新策略难评估。

---

## 10. Skill Discovery

**解决的问题：** Agent 不能只记住历史，还要把历史抽象成未来可直接调用的技能。

**基本做法：**

1. 从成功轨迹中发现重复操作模式。
2. 把模式封装成 skill、函数、API 或操作模板。
3. 为 skill 添加描述、前置条件和调用方式。
4. 后续任务中检索并组合 skill。

**代表论文：**

- [Voyager, 2023](https://arxiv.org/abs/2305.16291)：在 Minecraft 中积累可复用技能库。
- [SkillWeaver, 2025](https://arxiv.org/abs/2504.07079)：Web Agent 自动发现并打磨网站操作技能。

**优势：** Skill 是比 raw memory 更稳定的能力资产。

**局限：** 技能泛化边界难判断；技能库会膨胀和冲突。

---

## 11. Procedural Memory

**解决的问题：** 很多任务需要“如何做”的过程性知识，而不是事实记忆。

**基本做法：**

1. 将轨迹转化为步骤化 procedure。
2. 把 procedure 与适用场景绑定。
3. 后续任务中检索 procedure 并实例化参数。
4. 根据执行反馈更新 procedure。

**代表论文：**

- [Voyager, 2023](https://arxiv.org/abs/2305.16291)
- [SkillWeaver, 2025](https://arxiv.org/abs/2504.07079)
- [CASCADE, 2025](https://arxiv.org/abs/2512.23880)

**优势：** 特别适合网页操作、软件操作、机器人任务。

**局限：** 环境变化会让 procedure 失效，需要版本管理和验证。

---

## 12. Tool Creation

**解决的问题：** Agent 只靠已有工具会受限，需要能把重复计算、查询或操作封装成新工具。

**基本做法：**

1. 识别重复或复杂子任务。
2. 生成函数、脚本、API wrapper 或插件。
3. 用测试或执行结果验证工具。
4. 将工具加入 tool library。

**代表论文：**

- [CREATOR, 2023](https://arxiv.org/abs/2305.14318)：让 LLM 创建工具来分离抽象推理和具体执行。
- [Toolformer, 2023](https://arxiv.org/abs/2302.04761)：模型自监督学习工具调用。
- [Darwin Godel Machine, 2025](https://arxiv.org/abs/2505.22954)：Agent 修改自身代码，可视为更强的工具/代码自进化。

**优势：** 能把一次性推理变成可复用执行能力。

**局限：** 工具可能有 bug 或安全风险；需要测试、权限和沙箱。

---

## 13. Tool Selection / Tool RL

**解决的问题：** 有工具不等于会用工具；Agent 要学会何时调用、调用哪个、如何组合。

**基本做法：**

1. 给 Agent 一组可用工具。
2. Agent 在推理中决定是否调用工具。
3. 工具返回结果后继续推理。
4. 通过成功率、奖励或监督数据优化工具使用策略。

**代表论文：**

- [Toolformer, 2023](https://arxiv.org/abs/2302.04761)
- [ReTool, 2025](https://arxiv.org/abs/2504.11536)
- [ToolACE-R, 2025](https://arxiv.org/abs/2504.01400)

**优势：** 能把 Agent 从纯语言推理扩展到可执行推理。

**局限：** 工具调用错误会引入额外失败模式；工具结果也可能误导模型。

---

## 14. Prompt / Workflow Search

**解决的问题：** Agent 的执行效果高度依赖 prompt、步骤顺序和模块组合。

**基本做法：**

1. 定义候选 workflow 空间。
2. 在验证集或任务环境中运行候选 workflow。
3. 根据指标选择、变异或组合 workflow。
4. 保留表现更好的版本。

**代表论文：**

- [DSPy, 2023](https://arxiv.org/abs/2310.03714)：把 LM pipeline 变成可优化程序。
- [AFlow, 2024](https://arxiv.org/abs/2410.10762)：自动生成和优化 agentic workflow。

**优势：** 对工程系统很实用，往往不用换模型也能提升效果。

**局限：** 容易对小验证集过拟合；搜索空间大。

---

## 15. Agent Architecture Search

**解决的问题：** 单个固定 Agent 架构不一定适合所有任务，需要自动设计模块和角色结构。

**基本做法：**

1. 定义可组合模块，如 planner、executor、critic、memory、tool selector。
2. 搜索不同模块连接方式和角色分工。
3. 在任务集上评估架构。
4. 选择或进化更好的 agent architecture。

**代表论文：**

- [Automated Design of Agentic Systems, 2024](https://arxiv.org/abs/2408.08435)
- [AFlow, 2024](https://arxiv.org/abs/2410.10762)
- [Darwin Godel Machine, 2025](https://arxiv.org/abs/2505.22954)

**优势：** 能系统性优化 Agent 的组织结构。

**局限：** 评估成本高；架构搜索结果可能难解释。

---

## 16. Synthetic Task Evolution

**解决的问题：** Agent 需要源源不断的新任务来练习，而人工构造任务成本高。

**基本做法：**

1. 根据当前能力生成新任务。
2. 调整任务难度和多样性。
3. 过滤不可解、无意义或重复任务。
4. 将任务用于训练、评测或 curriculum。

**代表论文：**

- [Self-Instruct, 2022](https://arxiv.org/abs/2212.10560)
- [Evol-Instruct / WizardLM, 2023](https://arxiv.org/abs/2304.12244)
- [Absolute Zero, 2025](https://arxiv.org/abs/2505.03335)
- [R-Zero, 2025](https://arxiv.org/abs/2508.05004)

**优势：** 可扩展，能自动补足训练分布。

**局限：** 任务质量难控；模型可能只生成自己熟悉的任务。

---

## 17. Hard Case Mining

**解决的问题：** 平均样本对提升有限，真正有价值的是能力边界附近的失败样本。

**基本做法：**

1. 在任务集或线上日志中找失败样本。
2. 聚类失败原因。
3. 生成相似但更系统的训练/评测样本。
4. 用这些 hard cases 更新模型、记忆或 workflow。

**代表论文：**

- [STaR, 2022](https://arxiv.org/abs/2203.14465)
- [R-Zero, 2025](https://arxiv.org/abs/2508.05004)
- [TRACE, 2025](https://arxiv.org/abs/2510.00415)

**优势：** 提升效率高，适合生产系统的持续优化。

**局限：** 可能过度针对局部失败，损害泛化。

---

## 18. LLM-as-Judge

**解决的问题：** 很多 Agent 任务没有标准答案，需要自动评价器。

**基本做法：**

1. 给 judge 模型任务、答案、轨迹和评价标准。
2. judge 输出分数、偏好或错误解释。
3. 评价结果用于筛选样本、训练 reward model 或更新 Agent。

**代表论文：**

- [Self-Rewarding Language Models, 2024](https://arxiv.org/abs/2401.10020)
- [AdaRubric, 2026](https://arxiv.org/abs/2603.21362)

**优势：** 适用范围广，能评价开放式任务。

**局限：** judge 会有偏差；Agent 可能学会迎合 judge。

---

## 19. Rubric Evolution

**解决的问题：** 固定评分标准难以覆盖不同任务和不断变强的 Agent。

**基本做法：**

1. 根据任务类型生成评价 rubric。
2. 用样本结果检查 rubric 是否区分好坏。
3. 根据误判案例修改 rubric。
4. 用更新后的 rubric 评价后续任务。

**代表论文：**

- [AdaRubric, 2026](https://arxiv.org/abs/2603.21362)
- [EvoLM, 2026](https://arxiv.org/abs/2605.03871)

**优势：** 比单一 judge prompt 更结构化，更适合复杂 Agent 任务。

**局限：** rubric 本身也会被过拟合或利用。

---

## 20. Test / Verifier Generation

**解决的问题：** Agent 需要可执行、可重复的反馈，尤其在代码和工具任务中。

**基本做法：**

1. 从任务描述生成测试用例或 verifier。
2. Agent 生成解法。
3. 执行测试，得到明确反馈。
4. 根据失败信息修复或训练 Agent。

**代表论文：**

- [Let's Verify Step by Step, 2023](https://arxiv.org/abs/2305.20050)
- [V-STaR, 2024](https://arxiv.org/abs/2402.06457)
- [ReVeal, 2025](https://arxiv.org/abs/2506.11442)

**优势：** 反馈强，适合代码、数学、工具调用。

**局限：** 测试覆盖不全会导致虚假通过。

---

## 21. Dynamic Benchmark

**解决的问题：** 静态 benchmark 容易被刷榜和过拟合。

**基本做法：**

1. 根据当前模型能力生成或变异评测任务。
2. 用 verifier 或 reproduce 机制确认任务有效。
3. 保留能区分模型能力的任务。
4. 周期性更新 benchmark。

**代表论文：**

- [Benchmark Self-Evolving, 2024](https://arxiv.org/abs/2402.11443)
- [TRACE, 2025](https://arxiv.org/abs/2510.00415)
- [Agent-World, 2026](https://arxiv.org/abs/2604.18292)

**优势：** 更难被过拟合，能持续暴露能力边界。

**局限：** 可比性下降；历史分数和新分数难直接比较。

---

## 22. Environment Generation

**解决的问题：** Agent 的能力受限于环境多样性，需要自动生成交互环境。

**基本做法：**

1. 生成环境、任务或初始状态。
2. Agent 在环境中探索。
3. 根据表现调整环境难度。
4. 保存有学习价值的环境和任务。

**代表论文：**

- [POET, 2019](https://arxiv.org/abs/1901.01753)
- [PAIRED, 2020](https://arxiv.org/abs/2012.02096)
- [AdA, 2023](https://arxiv.org/abs/2301.07608)
- [Agent-World, 2026](https://arxiv.org/abs/2604.18292)

**优势：** 支持开放式学习和长期课程生成。

**局限：** 环境生成难保证真实有效；可能产生投机性策略。

---

## 23. Debate / Critic-Actor

**解决的问题：** 单 Agent 自我评价容易偏，需要多个角色互相检查。

**基本做法：**

1. Actor 生成答案或行动。
2. Critic 找问题。
3. Actor 修正。
4. Judge 或环境决定是否接受。

**代表论文：**

- [Multi-Agent Debate, 2023](https://arxiv.org/abs/2305.14325)
- [ReConcile, 2023](https://arxiv.org/abs/2309.13007)
- [SPC, 2025](https://arxiv.org/abs/2504.19162)

**优势：** 比单 Agent 反思更稳，能引入对抗性反馈。

**局限：** 多 Agent 可能形成错误共识；调用成本更高。

---

## 24. Teacher-Student

**解决的问题：** 强模型或强 Agent 的经验需要迁移给弱 Agent。

**基本做法：**

1. Teacher 生成任务、示范、反馈或评分。
2. Student 尝试完成任务。
3. Teacher 根据表现给纠正信号。
4. Student 更新参数、记忆、技能或 workflow。

**代表论文：**

- [Self-Instruct, 2022](https://arxiv.org/abs/2212.10560)
- [R-Zero, 2025](https://arxiv.org/abs/2508.05004)
- [SAGE: Multi-Agent Self-Evolution for LLM Reasoning, 2026](https://arxiv.org/abs/2603.15255)

**优势：** 能把强 Agent 的能力结构化迁移。

**局限：** Student 可能继承 Teacher 的偏差；Teacher 反馈成本高。

---

## 25. Log-to-Eval-to-Update

**解决的问题：** 业务 Agent 的真实失败发生在线上，需要把日志变成改进闭环。

**基本做法：**

```text
线上请求
-> Agent 执行轨迹
-> 失败检测
-> 根因归因
-> 生成 eval case
-> 更新 prompt / memory / skill / tool / workflow / model
-> 离线回放
-> A/B 测试
-> 灰度上线
```

**代表基础：**

- [DSPy, 2023](https://arxiv.org/abs/2310.03714)
- [AFlow, 2024](https://arxiv.org/abs/2410.10762)
- [SWE-agent, 2024](https://arxiv.org/abs/2405.15793)
- [AdaRubric, 2026](https://arxiv.org/abs/2603.21362)

**优势：** 最接近真实落地，能持续改善线上 Agent。

**局限：** 需要日志治理、隐私保护、评测隔离和上线风控。

---

## 26. Sandbox / Audit / Rollback

**解决的问题：** Self-Evolving Agent 会修改记忆、工具、workflow 甚至代码，需要防止错误进化和越权行为。

**基本做法：**

1. 所有工具和代码修改在 sandbox 中执行。
2. 每次更新都有版本号、diff、评测结果和审批记录。
3. 高风险更新需要 human-in-the-loop。
4. 线上异常时可快速 rollback。

**代表基础：**

- [Concrete Problems in AI Safety, 2016](https://arxiv.org/abs/1606.06565)
- [Goal Misgeneralization, 2022](https://arxiv.org/abs/2210.01790)
- [Your Agent May Misevolve, 2025](https://arxiv.org/abs/2509.26354)
- [Statistical Godel Machine, 2025](https://arxiv.org/abs/2510.10232)

**优势：** 让自进化从研究 demo 走向可控系统。

**局限：** 安全门控会降低进化速度；如何定义风险边界仍然开放。

