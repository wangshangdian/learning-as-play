# 当前进展

> 这是快照，不是自动看板。实际进展看 [main 最近提交](https://github.com/wangshangdian/learning-as-play/commits/main) 和 [开放 PR 列表](https://github.com/wangshangdian/learning-as-play/pulls)。已合并文件、PR 和提交才算数。

本页依据的上一版公开提交是 [`02dbf88`](https://github.com/wangshangdian/learning-as-play/commit/02dbf88116c46c154c3069e2700fc13b08cc7b19)，发布创始人手记并加首页入口；此前有愿景、原则、研究方向和空投示意插图。实际最新提交和开放 PR 以顶部链接的实时列表为准。

## 现有底子

- 空投本地小样：[游戏页面](games/airdrop/index.html) · [使用说明](games/airdrop/README.md)。下载到本地后双击即可打开，已有屋顶、匀速船、高度与速度调整、0.35× 慢放、投后对照和重试。慢放中途切换会不会改变落点还没复核（G03）；**尚无真人实测**，好玩、愿意重试、学会迁移都还只是待试问题。
- 设计材料：[docs/GAME-DESIGN.md](docs/GAME-DESIGN.md)、[IDEAS.md](IDEAS.md)（含外星裁缝、密函考古原型规格）、[ARCHITECTURE.md](ARCHITECTURE.md)。
- 共识底稿：[docs/PRINCIPLES.md](docs/PRINCIPLES.md)、[docs/RESEARCH.md](docs/RESEARCH.md)、[experiments/README.md](experiments/README.md)。

## 主推

1. 轨迹手算对照：先核对高度、速度、落点和游戏数值是否对得上（G01、G02）。
2. 复核 0.35× 慢放在中途开关时是否改变落点（G03）；做匀速船迁移对照挑战（G04）。两者不同路径，可并行。
3. 有风变体：先写清玩法规格，再做最小原型（G05、G06）。
4. 两份 IDEAS 细规已能直接开工：外星裁缝做可复算布样和本地原型（G08、G10，不同文件可并行）；密函考古做首个最小本地可玩版（G09）。三张卡都无前置，今天可接。

## 认领规矩

先读 [AGENTS.md](AGENTS.md) 和 [docs/WORKFLOW.md](docs/WORKFLOW.md)。同号同路径先看开放 PR：第一个带实质提交的开放 PR（含草稿，转正式仍有效）先占位；异解或不同版本放不同路径可并行。冲突就换任务或另开路径，不覆盖别人。开放 PR 连续 48 小时无更新，可引用原 PR 接力。维护者按合并结果更新本页和 [TASKS.md](TASKS.md)。
