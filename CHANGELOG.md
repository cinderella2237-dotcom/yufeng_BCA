# 更新日志 / Changelog

## v1.4.2 — 2026-12-09

- 新增兰博利德 B5002 即用型标准点及微孔板条件。
- 新增新赛美 WB6501 和赛文 SW201 自定义入口：未核实的标准梯度留空，SW201 的体积也留空，必须以实际说明书为准。


## v1.4.1 — 2026-11-29

- 直接添加 loading 支持相同体积及逐样不同体积。
- 统一浓度时直接读取平台计算的原样浓度与状态，只需填写对应的原体积，明确输入单位；过期结果需重新计算。
- 支持读取常规计算及手动曲线结果，跳过非正或无效浓度，并提示外推结果需要复核。


## v1.4.0 — 2026-11-29

- 精简页面空间，统一备份按钮字号。
- 重新设计 loading 配制：记忆模式，提供操作说明及演示；支持保留全部原样体积、自动计算最高可行最终浓度，并逐样输出浓度与体积。
- 手动线性曲线输入并入主流程，曲线保存移至结果区；无标准数据时不虚构 R² 或有效范围。
- 保留既有品牌、自定义方案及浏览器本地保存的曲线。


## v1.3.1 — 2026-11-29

- 新增 Loading 配制组件：自定义倍数、全部样品加 loading、统一最终浓度和体积，支持 RIPA、ddH2O 或其他补液，并检查不可配制情况。
- 新增线性标准曲线组件：手动输入或读取当前合格曲线，保存到当前浏览器，支持上下两行复孔粘贴并使用复孔均值计算；提醒跨实验复用和手填 R² 的局限。
- 新增 Elabscience E-BC-K318-M 和酷来博 Coolaber SK1070 微孔板示例，具体条件请核对所购批次说明书。
- 保留之前试剂盒、自定义方案、中英文切换和数据备份。

The release adds batch 1× loading preparation, reusable linear calibration curves, and manufacturer-linked examples for E-BC-K318-M and SK1070. Curves and protocols are stored in browser-local storage; raw experimental input is not saved automatically.
