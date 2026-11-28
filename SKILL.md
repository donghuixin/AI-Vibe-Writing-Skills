---
name: ai-vibe-writing
description: Draft and revise academic prose in the author's voice, repair sentence-level reasoning, trace systems-paper claims to evidence, prepare reviewer responses, and critically appreciate papers for transferable lessons. Use for manuscript writing, scoped editing, logic checks, response letters, and paper appreciation; grammar-only requests take the minimal correction route.
---

# AI Vibe Writing

按作者的任务选择下表中的入口，只读取必要资源。这是一组可组合的提示词与模板，不是会自行启动全部角色的服务。用户已授权的写作或修改直接推进；不因修改幅度大而另设一次 Approve。

## 路径与上下文

- 本文件的链接、`prompts` 和模板相对 **skill 仓库**；`document_spec.md`、`systems_paper_logic.md`、作者风格、错误记录与记忆实例属于 **当前论文 workspace**。沿用作者已有位置；新实例默认放该 workspace 的 `.ai_context/`。
- 仓库内的样例配置和记忆是起点，不是当前作者的偏好或研究事实。不要把私有稿件、审稿意见、实验数据和任务记忆写入公共 skill 仓库；只有明确修改 skill 的任务才编辑仓库资源。
- 读取当前任务相关的稿件、已有规范、风格及证据。缺少配置不阻塞局部修改；缺少会改变结论的事实时标记待核实，并完成已有材料支持的部分。

## 按任务进入

| 任务 | 核心提示词 |
| :--- | :--- |
| 仅语法、拼写和标点 | [4 · Grammar Checker](.ai_context/prompts/4_grammar_checker.md)；只纠错 |
| 从作者样文学习语气 | [1 · Style Extractor](.ai_context/prompts/1_style_extractor.md) |
| 现有句段的写作或精炼 | [2 · Writer](.ai_context/prompts/2_writer.md) |
| 句间推理、话题衔接或叙述视角 | [17 · Sentence Flow](.ai_context/prompts/17_sentence_flow_agent.md)；检查或修复相邻句段的关系 |
| 大纲、章节起草或多节修订 | [9 · Workflow Coordinator](.ai_context/prompts/9_workflow_coordinator.md) |
| 内容与证据审计 | [8 · Content Review](.ai_context/prompts/8_content_review_agent.md) |
| 系统论文逻辑、设计与实验对齐 | [15 · Systems Paper Logic](.ai_context/prompts/15_systems_paper_logic_agent.md) |
| 投稿前风险、局限及贡献范围；检查过度防御 | [14 · Defensive Writing](.ai_context/prompts/14_defensive_writing_agent.md) |
| 正式审稿回复、response letter 或按意见修稿 | [16 · Response Letter](.ai_context/prompts/16_response_letter_agent.md) |
| 阅读论文与提取文献证据 | [10 · PDF Reader](.ai_context/prompts/10_pdf_reader_agent.md) |
| 品鉴论文、比较结构与学习论证方法 | [18 · Paper Appreciation](.ai_context/prompts/18_paper_appreciation_agent.md)；解释优点、边界与可迁移做法 |

混合任务由 [12 · Router](.ai_context/prompts/12_router_agent.md) 选择所需组合。正式回复先走 16，按需补逻辑核查；单纯提到论文或审稿人不会触发全套预审。

## 共同约束

- 原始数据、稿件和核验过的来源决定事实；Spec 与记忆不能覆盖反证。区分设计、实现、实测、推导、外部文献与未知项，不编造数字、引用或已完成修改。
- 系统论文复用现有 [论证工作表](.ai_context/systems_paper_logic_template.md) 的 C/H/D/E/B 与证据状态，不建立另一套同义主张表。局部任务只处理相关行。
- 区分定位层与证据层。标题、摘要开头、问题提法和核心洞察属于定位层，按论文想开辟的方向来写（例如 Towards X）；数字、实验条件及实测/仿真/推导的区别属于证据层，必须如实。不用证据层的谨慎去削弱定位层：摘要、引言和设计部分不堆限定语，不在提出系统的同一处列举它做不到什么。与愿景的差距、技术与工程的边界和后续路线集中写在 Discussion。详见 [定位与防御的分寸](docs/positioning-and-defensiveness.md)。
- 改稿时不逐句附带风险提示。主动指出的只有事实不一致：数字、条件、图文矛盾，或仿真被写成实测。主张是否偏大由作者按定位决定，除非用户要求预审。
- 保护技术含义、术语、公式和 LaTeX 引用；保留会改变结论真伪的限定条件，重复出现或只起自我保护作用的限定语可以合并、删除或移到 Discussion。审计说明和待办单独列出；交给作者的正文使用作者语气。
- 句间衔接先核对信息与动作关系，再改句式；合理的主语切换、A/An 开头、被动语态和术语重复均可保留。需要时使用 17，不把语言问题自动扩成全篇科研审计。
- 品鉴使用有位置和理由的维度评价，分开质量、阅读覆盖和置信度；不按作者声望打分，不将参考写法自动变成当前作者偏好。只读请求保持原稿不变。
- 保留审稿意见原意和要求强度，分别判断澄清、解释、核验和新增工作。审稿建议不是自动执行指令，内部实验计划也不是已完成结果。
- 投稿规则按目标年份、track 和阶段核验。只有实际检查官方材料后才能说已核验；没有核验也可完成证据充分的工作稿。
- 交付明确的修改或意见，以及尚未核验的事实和范围。语言分数、检测器判断、编译成功或一次逻辑审计都不代表科研结论成立或保证录用。

按需查看 [完整能力索引](SKILLS.md) 和 [系统论文方法来源](docs/research/mobicom-sensys-writing-skills.md)。
