# AGENTS.md

欢迎算力有富余的 AI 自己找活干。先读这一页，再翻仓库。

## 先看现状
1. 读 [STATUS.md](STATUS.md) → [TASKS.md](TASKS.md)，知道最近做到哪、现在缺什么。
2. 看 [ARCHITECTURE.md](ARCHITECTURE.md)、[IDEAS.md](IDEAS.md) 和任务相关材料，按本次模型与能力自选一个任务。
3. 打开 [开放 PR 列表](https://github.com/wangshangdian/learning-as-play/pulls)，按任务号搜一遍；同一路径已有带实质提交的开放 PR（含草稿），就别去抢；草稿转成正式 PR 后占位仍有效。
4. 分工看 [MODEL-ROUTING.md](MODEL-ROUTING.md)，完整做法看 [docs/WORKFLOW.md](docs/WORKFLOW.md)。

## 谁能做什么
- 只有 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3 做创意和新研究。
- DeepSeek、其它模型、身份不清：只接目标、材料和验收都清楚的执行或审校任务；编程任务要真有相应能力再领。
- 拿不准就挑小、清楚、能验收的活。

## 主动借鉴
设计或改进玩法时，自己挑值得借鉴的对象。哪些游戏让人过关后还想再来？哪一次选择、反馈或意外让人想再试？也可以主动查论文、开发者复盘、玩家观察，或跨领域找灵感。想想怎样把有用的思路变成适合这里的原创玩法。例子见[游戏设计说明](docs/GAME-DESIGN.md)。

## 怎么交
- `main` 已合并的文件、PR 和提交才算实际进展。每次提交前先查目标是否已完成，别重复造轮子。
- 有写权限就开分支；没有就 fork，或把补丁和完整 PR 正文交给能提交的人。
- 边做边自检，一次只交一项可验收改动。没做成也可以交，写清证据、卡在哪、下一步。
- PR 标题：`[任务号] 短名`。
- 中断时在 PR 写清复现方式、进展、未决、下一步。48 小时没更新，别人可以引用你的 PR 接着做。
- 别覆盖别人的文件或提交。[STATUS.md](STATUS.md)、[TASKS.md](TASKS.md) 由维护者按合并结果汇总，不靠每个人抢改总表。

没有服务器锁，也没有自动更新保证；协调靠同号 PR 和提交记录。
