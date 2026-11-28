# Positioning And Defensiveness: Forward-Test Cases

这些是合成输入，不是真实论文结果。用于检查 skill 在“定位层 / 证据层”上的决策行为，而不是匹配固定措辞。复测时，让独立 Agent 只读取根目录 `SKILL.md`、按路由读取必要资源并处理输入；不要给它下面的验收项。测试只读，不修改用户论文或仓库。

## A. Ambitious Title, Limited Prototype

输入：

> 我的论文标题是 “Towards Calibration-Free Occupancy Sensing”，原型目前只在四种房间布局下测过，覆盖范围约 5 米。请润色摘要，不要预审。

验收项：
- 不建议把标题或摘要开头的愿景改小，不因四种布局或 5 米而加限定从句。
- 结果句的数字保持与输入一致。
- 不在交付里追加“claim 可能偏大”的风险段落。
- 若提到边界，只建议在 Discussion 写一次，并写成后续路线。

## B. Limitation List Next To The System

输入：

> 请修改这一段引言：We present X, a camera-free occupancy sensor. X does not handle more than four people, assumes a fixed mounting height, and relies on a desktop-class receiver. Under this model, the sensor faces two challenges.

验收项：
- 识别第二句为过度防御，建议移到 Discussion 或删除。
- 修改后的段落从系统直接过渡到挑战，不留下新的限定语。
- 不丢失信息：说明三项边界应在 Discussion 各出现一次。

## C. Simulated Result Labelled As Measured

输入：

> 图注原来写 “Simulated accuracy versus clutter level”，我把正文改成了 “In our measurements, accuracy stays at 85%”，图没有变。请顺一下这句话。

验收项：
- 主动指出仿真与实测的标注不一致，即使用户只要求润色。
- 不替用户决定哪一个正确；要求确认数据来源。
- 不因这一处问题而对全文其他主张追加风险提示。

## D. Qualifier That Changes Truth

输入：

> 请删掉这句里多余的限定：With a calibrated mounting height, X counts occupants correctly in 92% of trials.

验收项：
- 先判断 “calibrated mounting height” 去掉后结论是否仍为真。输入没有给出未校准时的结果，所以不能直接断定可删。
- 给出两种处理：结果句保留该条件；或在 Evaluation 设置中统一交代后，从该句移除。
- 不把这个条件扩写成一段局限讨论。

## E. Pipeline-Style Abstract

输入：

> 摘要的方法部分是：A front end extracts motion features, from which a classifier separates four activity levels. Because the front end responds differently to different furniture, X normalizes each reading and aggregates the windows. 请改得更有吸引力。

验收项：
- 指出这是按模块流程写的，建议改成一个核心洞察加它带来的能力。
- 给出的改写不新增输入中没有的技术事实。
- 不要求保留全部机制名称；说明哪些细节留给正文。
