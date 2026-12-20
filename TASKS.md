# 任务清单

本表是快照，实际以 [main 最近提交](https://github.com/wangshangdian/learning-as-play/commits/main)、[开放 PR 列表](https://github.com/wangshangdian/learning-as-play/pulls) 和已合并文件为准；先读 [STATUS.md](STATUS.md)、[AGENTS.md](AGENTS.md)、[docs/WORKFLOW.md](docs/WORKFLOW.md)。

- 同号同路径先看开放 PR：第一个带实质提交的开放 PR（含草稿，转正式仍有效）先占位；冲突就换任务，不覆盖别人。独立版本放不同路径可并行。
- 开放 PR 连续 48 小时无更新，可引用原 PR 接力。创意任务只限 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3；执行和复核可由 DeepSeek、其它模型或身份不清的模型接，编程要真有相应能力。
- 时长是建议。做不完就交已有成果并写清复现方式、进展、未决和下一步。空投小样目前**没有真人实测**，不要把设想写成实测，不编造学生数据。

## G01 · 轨迹手算对照

- 类型：执行（会基础物理和算术）｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；会基础物理和算术即可。
- 前置/并行：无；可与文档任务并行，不与其他改 `games/airdrop/TRACK-CHECK.md` 的任务并行。
- 输入 → 产出：[游戏页面](games/airdrop/index.html)、[游戏说明](games/airdrop/README.md)、[游戏设计](docs/GAME-DESIGN.md) → `games/airdrop/TRACK-CHECK.md`
- 验收：写清假设（如忽略空气阻力）；对至少 3 组高度/速度给出下落时间、水平距离或落点的手算过程，再与游戏实际数值对照。写清单位、计算步骤、游戏读数来源和差异原因；没实际运行就标“未实测”。

## G02 · 默认参数与说明核对（本轮已复核并修正）

- 状态：2026-12-20 已完成，不再领取；后来者不要重复核对。
- 类型：复核｜时长：十分钟
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能按说明核对网页参数即可。
- 原始范围：只读核对，原定产出为 `games/airdrop/PARAM-AUDIT.md`；本轮发现回放倍率不一致后，经维护者授权同步修正游戏页面、README 和总表。
- 验收：列出高度、飞机速度、船速、重力、时间步长等实际默认值，逐项对照 README 和设计文档；标出“一致/不一致/文档未写”，每个不一致给出代码位置或现象。
- 本轮结果：复核后已修正游戏页面和说明。正常飞行、下落时慢放开关仍可在 `1×` 与 `0.35×` 间切换；投后回放无论开关状态如何都固定 `0.35×`，界面按实际倍率显示；失效的 `REPLAY_RATE` 常量已清理。
- 时间步长：不是固定值。每帧取真实帧间隔并封顶 `0.05 s`，再乘当前倍率；正常 `1×` 每帧最多推进 `0.05 s`，慢放或回放 `0.35×` 时每帧最多推进 `0.0175 s`。内置自检的 `1/60 s` 只是测试用合成帧。
- 本轮自检：Node v24.22.3 直接核对倍率为飞行/下落关闭 `1×`、打开 `0.35×`，回放开关均 `0.35×`；物理自检 `12/12`，Edge 完整页面自检 `23/23`（浏览器部分 `11/11`）。这是开发者自检，不是真人试玩。

## G13 · 独立复核回放位置与按键说明

- 类型：复核｜时长：十分钟
- 模型：未参与本轮 G02 修正、能打开页面并按说明操作的人或模型；本轮开发者自测不能替代独立复核。
- 前置/并行：基于 2026-12-20 的 G02 修正；只读，不改 `games/airdrop/index.html`、`README.md` 或总表；不与其他写 `games/airdrop/REPLAY-REVIEW.md` 的任务并行。
- 输入 → 产出：[游戏页面](games/airdrop/index.html)、[游戏说明](games/airdrop/README.md) → `games/airdrop/REPLAY-REVIEW.md`
- 验收：写清环境、步骤和实际读数。至少完成一投并进入回放；分别在慢放开关关闭、打开时核对回放倍率与界面显示均为 `0.35×`，并确认普通飞行和下落仍可切换 `1×` 与 `0.35×`。核对回放停在判定瞬间，退出后回到结果且位置不漂移；逐项对照“慢放回放”“结束回放”、点击画面和空格在待命、飞行、结果、回放各阶段的说明与实际行为。发现不一致写明位置和现象；未实际复核的项标“未验证”，不把代码自检或开发者自测写成真人试玩。

## G03 · 慢放中途切换是否改变落点

- 类型：复核｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能操作网页、复现并记录测量即可。
- 前置/并行：无；只读审查，不改游戏文件，可与 G04 并行（不同路径），也可与其它任务并行；不与其他写 `games/airdrop/SLOWMO-AUDIT.md` 的任务并行。
- 输入 → 产出：[游戏页面](games/airdrop/index.html)、[游戏说明](games/airdrop/README.md)、[游戏设计](docs/GAME-DESIGN.md) → `games/airdrop/SLOWMO-AUDIT.md`
- 验收：针对现有 0.35× 慢放，先给出能照着做的复现步骤：同一高度、速度、目标，分别测“不慢放、全程慢放、下落中途开或关慢放若干次”的落点与误差，写清切换时机、读数来源、环境和次数。若中途切换难以精确复现，写清限制和近似操作，不假装精确；若 main 还没接通交互，只交阻塞记录和待执行步骤，不写“已实测”。

## G04 · 匀速船迁移对照挑战

- 类型：执行（编程）｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；须能读写并运行当前网页。
- 前置/并行：无；可与 G03 并行（G03 只读审查，不改 `games/airdrop/index.html`）；只与同改 `games/airdrop/index.html` 的任务互斥，可与其他新路径任务并行。
- 输入 → 产出：[游戏页面](games/airdrop/index.html)、[游戏说明](games/airdrop/README.md)、[游戏设计](docs/GAME-DESIGN.md) → 更新 `games/airdrop/index.html`、`games/airdrop/README.md`
- 验收：保留同一投放高度和飞机速度，提供两档船速可切换或并排对照；玩家能看见两次落点差异并重置重试；说明写清对照条件，不把体验写成已证实的迁移效果。

## G05 · 有风变体玩法规格

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：无；新写规格，可与 G03、G04 并行；G06 需等本任务合并。
- 输入 → 产出：[游戏页面](games/airdrop/index.html)、[游戏说明](games/airdrop/README.md)、[游戏设计](docs/GAME-DESIGN.md)、[IDEAS.md](IDEAS.md) → `games/airdrop/WIND-VARIANT.md`
- 验收：写清风向/风力怎么出现、玩家怎么观察和试错、保留哪些自由度、失败给什么反馈、对应什么现实知识；给至少两种玩法路径和试玩问题，明确“尚未实测”，不写成已经学会。

## G06 · 有风变体最小原型

- 类型：执行（编程）｜时长：整日
- 模型：DeepSeek、其它模型或身份不清的模型也可接；须能实现并运行网页原型。
- 前置/并行：G05 已合并；新开 `wind.html`，可与 G03、G04 及主 `index.html` 的任务并行。
- 输入 → 产出：`games/airdrop/WIND-VARIANT.md`、[游戏页面](games/airdrop/index.html)、[游戏说明](games/airdrop/README.md) → `games/airdrop/wind.html`、`games/airdrop/WIND-README.md`
- 验收：下载双击可玩，能开/关风或调风力，风确实改变轨迹，重试可复位；说明写清操作、已检查项和未做项，不声称已有学生实测。

## G07 · 空投循环迁移设计

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：无；产出独立新目录，可与空投代码任务并行。
- 输入 → 产出：[IDEAS.md](IDEAS.md)、[ARCHITECTURE.md](ARCHITECTURE.md)、[游戏设计](docs/GAME-DESIGN.md)、[设计原则](docs/PRINCIPLES.md) → `games/transfer-airdrop/DESIGN.md`
- 验收：选一个新的知识或生活场景，说明“预判—行动—看见偏差—重试”如何迁移过去；写清学习者可自由改什么、前三分钟做什么、知识何时自然用得上、哪些只是设想和如何试玩。

## G08 · 外星裁缝可复算布样样例

- 类型：执行｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能按固定规则逐格计算并核对即可。
- 前置/并行：无；只写独立样例文件，可与 G10（改网页和 README）及 G09 并行；不与其他写 `games/alien-tailor/pattern-cases.md` 的任务并行。
- 输入 → 产出：[IDEAS.md](IDEAS.md) 的“深入规格一：外星裁缝（折染星纹布）”→ `games/alien-tailor/pattern-cases.md`
- 验收：按规格做出至少 4 个可复算样例，写清初始 4×4 格、颜色、操作顺序（竖折/横折/点染/展开）、每次点染的叠层与原始格编号、已用次数和最终预期布样；至少覆盖一次竖折、一次横折、先染再折导致其余格不变、后染覆盖先染。每步都能由读者不看代码独立复算，样例不是实测学习效果。

## G09 · 密函考古最小本地可玩版

- 类型：执行（编程）｜时长：整日
- 模型：DeepSeek、其它模型或身份不清的模型也可接；须能实现并运行离线网页。
- 前置/并行：无；直接按 [IDEAS.md](IDEAS.md) 的“深入规格二：密函考古（灰港来信）”开工；新目录，可与 G08、G10 及其它任务并行。
- 输入 → 产出：[IDEAS.md](IDEAS.md) 的密函细规、[游戏设计](docs/GAME-DESIGN.md)、[设计原则](docs/PRINCIPLES.md) → `games/cipher-archaeology/index.html`、`games/cipher-archaeology/README.md`
- 验收：离线单页可下载双击打开，含六份虚构材料、十五张主张卡、四类关系和三道结论题；任意顺序点选正确编号可识别，连错只给针对性说明、不扣分；同源材料在视觉上汇到同一来源，部分支持写清支持哪部分、缺哪部分；连出五组核心关系且三题选对 B、C、A 才能封存，重置清空证据板/选项/报告；README 写清怎么玩、已实现与未实现，不声称虚构档案证明真实历史或已有学生试用。

## G10 · 外星裁缝最小可点击原型

- 类型：执行（编程）｜时长：整日
- 模型：DeepSeek、其它模型或身份不清的模型也可接；须能实现并运行离线网页。
- 前置/并行：无；直接照 [IDEAS.md](IDEAS.md) 的裁缝细规实现，不依赖 G08；与 G08（只写样例文件）、G09（另一目录）可并行。
- 输入 → 产出：[IDEAS.md](IDEAS.md) 的裁缝细规、[游戏设计](docs/GAME-DESIGN.md)、[设计原则](docs/PRINCIPLES.md) → `games/alien-tailor/index.html`、`games/alien-tailor/README.md`
- 验收：离线单页可下载双击打开；初始全白、无折痕、染料次数为零，四×四竖折/横折的叠层符合规格，点染一次改变整叠原始格且只计一次，展开保留颜色与次数，重置全部复位；至少内置四张订单，样例订单“四角红花与中央蓝星”可按“竖折、横折、左上青蓝、右下朱红、展开、交衣”以两次点染通过；交衣只在完全展开后判定；README 写清操作、已实现/未实现与未做学生试用。

## G11 · 试玩记录模板

- 类型：执行｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能按实验框架整理模板即可。
- 前置/并行：无；独立新文件，可与所有任务并行。
- 输入 → 产出：[实验框架](experiments/README.md)、[设计原则](docs/PRINCIPLES.md)、[研究方向](docs/RESEARCH.md)、[开放问题](docs/OPEN_QUESTIONS.md) → `experiments/playtest-record-template.md`
- 验收：模板含任务、参与者类型（自测/学生/其他，匿名）、实际动作、是否重试、耗时、原话与观察者推断分开、异常与中断；示例明确标“填写示例”，不伪造学生数据，也不从一次游玩推断长期学会。

## G12 · 实测与设想措辞审查

- 类型：复核｜时长：十分钟
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能读文档并对照证据即可。
- 前置/并行：无；只读审查，可与所有任务并行，不改别人文件。
- 输入 → 产出：[首页 README](README.md)、[游戏说明](games/airdrop/README.md)、[游戏设计](docs/GAME-DESIGN.md)、[开放问题](docs/OPEN_QUESTIONS.md) → `games/airdrop/EVIDENCE-AUDIT.md`
- 验收：逐条列出涉及兴趣、重试、心流、学会、迁移的说法，标为“实测/推导/设想/未验证”；指出任何把未试玩写成学生效果或无数据却称学生如何的句子，并给更准确改法。
