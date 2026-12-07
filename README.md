# 装机助手 Skill（PC Build Assistant）

[![Version](https://img.shields.io/badge/version-0.4.0-blue)](https://github.com/gongyu0918-debug/pc-build-assistant-skill/releases/tag/v0.4.0)
[![ClawHub downloads: 6,440](https://img.shields.io/badge/ClawHub%20downloads-6%2C440-2f80ed)](https://clawhub.ai/gongyu0918-debug/skills/pc-builder-assistant)
[![SkillHub downloads: 39,475](https://img.shields.io/badge/SkillHub%20downloads-39%2C475-2f855a)](https://skillhub.cn/skills/user_f3d82da7/zhuangji-assistant-skill)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

让 AI 像熟悉中文 DIY 硬件市场的装机工程师一样，基于 **8,401 条本地配件规格库、双源 3 天按需实时报价刷新、双向价格校准与自动兼容严检**，帮你完成台式机预算装机、旧机升级、配置单排雷、游戏帧率参考与本地大模型显存/内存选型（同时支持英文配单与问答）。

## 它解决什么问题

直接让通用大模型配电脑，最容易踩四个坑：**编造型号或乱估价格**、**纸面兼容但装机卡壳**（接口/内存代际错配、长显卡塞不进机箱、冷排/风冷限高冲突、电源余量或 16Pin 供电不足）、**配色跑偏或漏算机箱预算**，以及**拍脑袋猜游戏帧率与本地 AI 显存**。

装上这个 Skill 后，AI 在对话时会自动查询配件库、按需刷新报价并跑完兼容校验（纯 Python 3 标准库，零第三方依赖），把每次回复收束到**具体可买型号、带参考日期的报价、分档兼容结论与下单前复核清单**。

## 核心效果

- **整机配单与预算闭合**：覆盖核显办公、2K/4K 游戏与直播、剪辑/3D 生产力、本地 AI、纯白/黑无光海景房及 mATX/ITX 主机；逐行列清八大件具体型号、核心规格、参考单价、整机总价与预算差额，不漏算机箱或拿区间糊弄预算。
- **自动兼容严检与排雷**：自动校验平台插槽、DDR 代际、主板版型与机箱限长、散热限高/冷排、电源功率与 16Pin 供电，以及按需检查采集卡 PCIe 槽、USB4/雷电接口；发现硬冲突直接换件，缺失尺寸字段如实单列复核项，不粉饰“完全兼容”。
- **双源 3 天按需报价刷新 + 双向校准 + 导入自有报价**：报价未满 3 天零网络请求秒级响应，满 3 天自动拉取双源公开渠道并做交叉核价（双源一致优先、异常虚高或低价自动降权提示，主源波动时自动容灾兜底）；支持回看历史版本涨跌，也支持直接发文字或报价单截图，按你自己的渠道或外币价格配单。
- **游戏帧率 & 本地大模型双向选型**：基于实测基线给出游戏帧率区间参考；既可由显卡显存/系统内存评估能跑多大的本地模型（7B/14B/32B/70B），也可由目标参数量反推显卡候选。

## 怎么安装

无需折腾命令行，直接用自然语言让你的 AI 客户端安装即可：

- **一句话让 AI 安装**：把本仓库地址发给支持 Skill 的客户端（如 Claude Code、Codex、OpenClaw、WorkBuddy 等），直接说：
  > “帮我安装这个装机助手 Skill：https://github.com/gongyu0918-debug/pc-build-assistant-skill”
- **平台商店直接添加**：也可在 [SkillHub（DIY装机助手）](https://skillhub.cn/skills/user_f3d82da7/zhuangji-assistant-skill) 或 [ClawHub（PC Build Assistant）](https://clawhub.ai/gongyu0918-debug/skills/pc-builder-assistant) 一键安装（ClawHub 按平台协议采用 MIT-0）。

## 直接这样用

装好后无需背提示词，像跟懂硬件的朋友聊天一样说预算和需求就行：

- **预算整机**：“预算 8000，主玩 2K 3A 游戏，黑色无光注重散热和静音，帮我配一套。”
- **外观海景房**：“预算 12000，纯白海景房，主玩 2K 高刷 FPS 和 3A，配色统一。”
- **核显办公**：“预算 3800 左右，日常办公多开表格，不要独显，稳定省心就行。”
- **本地 AI / 生产力**：“想本地跑 14B～32B 量化模型顺便剪 4K 视频，预算 25000，算下显存需求并配一台主机。”
- **旧机升级 / 排雷**：“我现在有 i5-13490F、B760M D5 和 750W 电源，机箱限长 330mm，花 4500 升级显卡帮我选卡并查兼容。” / “帮我看看店家这份 9800X3D + RTX 5070 配置单有没有坑。”
- **导入报价 / 查涨跌 / 英文配单**：直接发渠道或美元报价截图让它按表配单，问“这款 RTX 5070 最近几个版本是涨是跌”，或直接英文提问（如 `Build a ~$1,500 1440p compact mATX PC with no RGB`）。

## 使用说明与边界

- **报价仅供参考**：所有报价整理自公开渠道并附带参考日期，不代表实时成交价或库存承诺；下单前请自行核对实时价格、保修、具体型号后缀、颜色版本、尺寸与供电接口。
- **币种与英文口径**：默认使用中国市场人民币参考价；导入自有外币报价时按该单一币种汇总、不与人民币混算；无外币报价时的英文请求仅在需要时附加汇率估算并保留人民币原价。
- **中立与范围**：候选排序基于公开渠道覆盖与数据完整度，不代表任何品牌背书或贬损；仅限台式机 DIY 选购、升级与兼容评估，不适用于笔记本、服务器采购或下单支付。

## 版本与许可

- 当前版本：**`0.4.0`**（Skill slug：`pc-build-assistant`，展示名称：`PC Build Assistant`；更新历史见 [GitHub Releases](https://github.com/gongyu0918-debug/pc-build-assistant-skill/releases)）。
- 开源协议：[MIT License](LICENSE)（同作者姐妹仓库：[中文公文写作 Skill](https://github.com/gongyu0918-debug/chinese-official-writing-skill)、[中文论文写作 Skill](https://github.com/gongyu0918-debug/chinese-academic-writing-skill)）。
- 问题反馈：请提交 [GitHub Issue](https://github.com/gongyu0918-debug/pc-build-assistant-skill/issues)。
