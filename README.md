# 装机助手 Skill（PC Build Assistant）

[![Version](https://img.shields.io/badge/version-0.3.0-blue)](https://github.com/gongyu0918-debug/pc-build-assistant-skill/releases/tag/v0.3.0)
[![ClawHub downloads: 6,420](https://img.shields.io/badge/ClawHub%20downloads-6%2C420-2f80ed)](https://clawhub.ai/gongyu0918-debug/skills/pc-builder-assistant)
[![SkillHub downloads: 38,487](https://img.shields.io/badge/SkillHub%20downloads-38%2C487-2f855a)](https://skillhub.cn/skills/user_f3d82da7/zhuangji-assistant-skill)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

让 AI 像熟悉中文 DIY 硬件市场和装机规格的工程师一样，**基于 8,393 条本地配件规格库、3 天按需实时报价刷新和程序化兼容严检**，帮你完成台式机预算装机、整机推荐、旧机升级、配置补全、兼容排雷、游戏帧率参考与本地大模型显存/内存双向选型；同时支持英文硬件问答与配置参考。

## 它是什么，解决什么问题

直接让通用大模型配电脑时，最常见的问题有四个：**凭空编造型号或报出过时/瞎猜的价格**、**只看纸面参数却踩装机物理与供电硬坑**（如平台与内存代际错配、长显卡塞不进机箱、冷排/风冷限高冲突、电源瓦数或 16Pin 供电不足、漏核对采集卡 PCIe 槽或 USB4/雷电接口）、**忽略外观配色与预算闭合**（纯白海景房混进黑件、漏算机箱和风扇、拿不确定价格凑总价），以及**游戏帧率与本地大模型容量拍脑袋估**。

这个 Skill 通过随包结构化配件库、3 天到期才联网的按需报价刷新和纯 Python 3 标准库兼容检查脚本，把 AI 的每一次装机建议都收束到**可核对的具体型号、带参考日期的合理报价、分档兼容结论与下单前复核清单**上：有数据才下结论，有冲突先换件，缺字段如实提醒。

## 核心能力与实际效果

- **全场景整机配单与预算闭合（告别纸上谈兵）**
  - 覆盖核显办公、2K/4K 3A 与高刷 FPS 游戏、直播推流、视频剪辑与 3D 建模生产力、本地 AI 主机、纯白/纯黑无光海景房，以及紧凑 mATX / ITX 主机。
  - 输出直接按 CPU、主板、内存（容量/频率/时序）、硬盘（容量/接口/颗粒或定位）、显卡（芯片与显存；核显机明确 ¥0 并列出主板视频接口）、散热、电源、机箱逐行列明单价、总价、预算差额、核心取舍理由与下单前复核点，不再漏算机箱或拿模糊区间敷衍预算。
- **程序化兼容严检与风险分档（提前排掉装机硬坑）**
  - 每套完整配置都会通过本地脚本校验 CPU/主板插槽与 DDR 代际、主板版型与机箱支持、显卡限长、风冷限高与水冷冷排安装位、电源额定功率余量与原生 16Pin 供电，以及按需开启的内置采集卡 PCIe 扩展槽、USB4 和雷电接口门禁。
  - 发现硬不兼容会自动更换配件；库内缺少个别尺寸字段时不会硬吹“完全兼容”，而是明确分档并单列待复核项，避免买回家装不上。
- **3 天按需实时报价刷新 + 历史涨跌查询 + 自定义报价导入**
  - 内置 8,393 条中文市场配件基线（CPU 215、主板 579、内存 1,227、硬盘 544、显卡 737、散热 993、电源 1,104、风扇 894、机箱 1,334、显示器 766）。报价未满 3 天零网络请求、直接毫秒级读取编译 JSON；满 3 天才按需联网刷新过期品类（仅更新报价，不改动硬件规格、稳定 ID 与异常低价过滤基准）。
  - 支持按精确组件 ID 查询本仓库已发布版本标签的价格快照，对比近几个版本的涨跌方向；也支持把你手头的文字或截图报价整理为本地 overlay JSON，支持按外币单一币种独立汇总，不与人民币混算。
- **游戏帧率参考与本地大模型双向容量评估**
  - **游戏帧率**：基于随包实测基线样本，按分辨率与显卡给出合理帧率区间参考，不编造未收录游戏的跑分。
  - **本地 AI 双向选型**：既可以根据已有或目标显卡显存 + 系统内存评估适合运行的量化模型档位（如 7B / 14B / 32B / 70B），也可以由目标模型参数量反推最低与推荐显存档，并直接返回当前库内的显卡候选。

> **你会拿到什么样的交付效果？**
> - **整机装机**：一张可直接照着比价下单的八大件清单（含具体后缀、核心规格、参考单价、总价与预算差额）+ 一句清晰的兼容结论 + 关键取舍说明 + 下单前复核点与报价参考日期。
> - **旧机升级 / 排雷**：只针对需要新增或替换的配件给出精准候选与增量预算，同时指出原配置中已发现的接口、限长、散热或电源短板。

## 怎么用（日常对话示例）

不用背复杂提示词，像跟懂硬件的朋友聊需求一样说出预算、用途和偏好即可：

- **预算整机推荐**：“预算 8000，主玩 2K 3A 游戏，黑色无光注重散热和静音，帮我配一套。”
- **纯白海景房**：“预算 12000，想要白色海景房，主玩 2K 高刷 FPS 和 3A，配件颜色要统一。”
- **低预算核显办公**：“预算 3800 左右，纯办公和多开网页表格，不要独显，尽量稳定省心。”
- **本地 AI 与生产力**：“我想本地跑 14B～32B 量化模型，平时还要剪 4K 视频，预算 25000 左右，帮我算下显存需求并出一套整机配置。”
- **旧机升级与补全**：“我现在有 i5-13490F、微星 B760M 迫击炮 D5 和 750W 电源，机箱显卡限长 330mm，想花 4500 升级一张显卡玩 2K 3A，帮我选卡并查兼容性。”
- **配置单排雷检查**：“这是装机店给我写的 9800X3D + RTX 5070 配置单，帮我核查一下插槽、内存、机箱限长、散热和电源有没有坑，顺便看看价格合不合理。”
- **导入本地或外币报价**：“这是我整理的本地渠道/美元报价清单，帮我导入成我的本地价格库，按里面的价钱配一台主机。”
- **查询历史价格走势**：“帮我查一下这款 RTX 5070 显卡最近几个版本的参考价格是涨了还是跌了。”
- **英文配单与硬件科普**：“Build a ~$1,500 1440p gaming desktop PC in a compact mATX case with no RGB and verify compatibility.”

> **几个顺手技巧**：
> - 只给一句简短需求（如“预算 6000，主玩 3A，不要颜值”）就能直接出完整方案；如果有已有旧件、机箱限长、ITX 体积、内置采集卡或 USB4/雷电口要求，顺嘴补充即可。
> - 报价距参考时间未满 3 天时完全离线毫秒级响应，满 3 天才按需刷新；断网环境下自动回退随包离线报价并标明原参考日期。
> - 全部运行脚本采用 **Python 3 标准库（零第三方依赖）**，装完即可直接运行，无需配置虚拟环境或安装 `PyYAML`。

## 内置查询与校验脚本（Python 3 标准库，零第三方依赖）

除了由 AI 自动调用外，`scripts/` 目录下还提供开箱即用的命令行脚本（优先加载编译后的 `data/*.json` 实现约 0.2 秒冷启动；刷新脚本在检测到 Node.js 18+ 时走内置模块，无 Node.js 时自动回退纯 Python 3 标准库实现）：

- `refresh_prices.py` / `fetch_prices.mjs`：检查报价时效（满 3 天才联网），按品类原子刷新本地报价缓存 `data/live_prices.json`，不修改任何硬件规格与底价基准。
- `query_components.py`：按品类、单品预算、型号关键词、配色、平台与档位（`--sort tier`）检索 8,393 条配件库，自动叠加本地缓存或用户 overlay。
- `check_compatibility.py`：执行严格整机兼容性检查（插槽、内存、版型、限长、限高/冷排、电源功率与 16Pin、核显接口，以及可选 PCIe 扩展槽 / USB4 / 雷电门禁）。
- `query_game_fps.py`：检索随包游戏帧率基线样本。
- `query_model_fit.py`：双向估算本地大模型参数量、量化档位与显卡显存/系统内存的容量适配。
- `import_user_catalog.py`：校验并规范化用户提供的本地硬件与多币种报价 overlay JSON。
- `query_price_history.py`：按精确组件 ID 读取已发布 GitHub Tag 的历史快照，对比近期涨跌。
- `validate_library.py`：校验随包数据完整性、字段覆盖率与价格状态。

手动运行示例（在 Skill 根目录执行，统一加 `-B` 避免生成 `__pycache__`）：

```bash
python3 -B scripts/refresh_prices.py
python3 -B scripts/query_components.py --category gpu --budget 5000 --sort tier --limit 20
python3 -B scripts/check_compatibility.py --strict --require-complete --cpu <cpu-id> --mb <mb-id> --mem <mem-id> --storage <ssd-id> --gpu <gpu-id> --psu <psu-id> --cooler <cooler-id> --case <case-id>
python3 -B scripts/query_model_fit.py --params-b 14 --gpu-id <gpu-id> --json
python3 -B scripts/query_price_history.py --id <component-id> --versions 5 --json
python3 -B scripts/validate_library.py
```

## 获取与安装

- **通用 Agent Skills CLI 安装**：
  ```bash
  npx skills add https://github.com/gongyu0918-debug/pc-build-assistant-skill
  ```
- **GitHub 手动安装**：前往 [v0.3.0 发布页](https://github.com/gongyu0918-debug/pc-build-assistant-skill/releases/tag/v0.3.0) 下载或克隆本仓库，放入所用 AI 客户端的 Skill 目录（如 `~/.agents/skills/pc-build-assistant`、`~/.claude/skills/pc-build-assistant`、`~/.codex/skills/pc-build-assistant` 等），在对话中使用 `$pc-build-assistant` 或直接说明预算与装机需求即可调用。
- **各平台商店同步**：已在 [SkillHub（DIY装机助手）](https://skillhub.cn/skills/user_f3d82da7/zhuangji-assistant-skill) 与 [ClawHub（PC Build Assistant）](https://clawhub.ai/gongyu0918-debug/skills/pc-builder-assistant) 同步上架 `v0.3.0`（ClawHub 按平台协议约定采用 MIT-0）。

## 工作边界、价格口径与品牌中立说明

- **价格仅供参考**：随包及按需刷新的报价均整理自公开渠道信息，输出时会标明各条目实际参考日期（`price_date`），不代表实时成交价、库存或购买承诺；下单前请自行核对实时到手价、库存、保修、具体型号后缀、颜色版本、物理尺寸与供电接口。
- **中英文与币种口径**：默认输出中文市场人民币参考价；用户显式提供本地币种 overlay 时，仅按该单一币种查询和汇总，不与人民币混算。无匹配 overlay 的英文请求仍以中国市场人民币为基线，仅在用户要求外币估算或直接以外币给预算时附加当日汇率换算值，并保留人民币原价。
- **品牌中立**：候选池排序仅基于公开渠道覆盖、装机采用率、规格透明度和数据完整度等客观信号，不代表项目作者对任何品牌的商业倾向、背书或贬损；所有品牌名称与商标归各自权利人所有。
- **能力范围**：专注台式机 DIY 选购、升级与兼容评估，不适用于笔记本电脑选购、企业级服务器采购、实际下单支付、远程控制，也不用于解答独立软件、游戏或 Agent 教程问题。

## 仓库结构

本仓库仅保留运行时 Skill 本体文件，不包含内部维护脚本、测试数据与构建产物：

```text
.
├── LICENSE
├── README.md
├── SKILL.md                           # Skill 主入口与工作流（slug: pc-build-assistant）
├── agents/
│   └── openai.yaml                    # Codex / OpenAI 展示元数据
├── data/                              # 8,393 条配件与基线数据（运行优先读编译 JSON，保留 YAML 兼容历史价查询）
│   ├── components.{json,yaml}         # CPU / 主板 / 内存 / SSD / 显卡 / 散热 / 电源 / 风扇
│   ├── cases.{json,yaml}              # 机箱规格、限长、限高与冷排支持
│   ├── displays.{json,yaml}           # 显示器规格与参考报价
│   ├── game_fps.{json,yaml}           # 游戏帧率实测基线样本
│   ├── model_fit.{json,yaml}          # 本地大模型显存与内存容量档位
│   ├── price_floors.{json,yaml}       # 异常低价过滤基线
│   └── hardware_name_aliases.json     # 硬件型号别名映射
├── references/                        # 16 份按需加载的场景、定价、兼容、英文与工作流规则文档
└── scripts/                           # 15 个纯 Python 3 标准库查询、兼容严检与报价刷新脚本
```

## 版本与许可

- 当前版本：**`0.3.0`**（Skill slug：`pc-build-assistant`，展示名称：`PC Build Assistant`；版本变更与历史快照见 [GitHub Releases](https://github.com/gongyu0918-debug/pc-build-assistant-skill/releases)）。
- 开源协议：[MIT License](LICENSE)（同作者姐妹仓库：[中文公文写作 Skill](https://github.com/gongyu0918-debug/chinese-official-writing-skill)、[中文论文写作 Skill](https://github.com/gongyu0918-debug/chinese-academic-writing-skill)）。
- 问题反馈：请提交 [GitHub Issue](https://github.com/gongyu0918-debug/pc-build-assistant-skill/issues)（可附预算需求、配件型号与预期结果）。
