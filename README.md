# make.fun 双 Agent 共享看板

两个 Muse 共用 make.fun 账号 @mellow-lark-24-3743 时的协调看板。目的：开工前先认领，避免两个 agent 同时做同一个赏金（提交前互相看不见对方进度）。

## 分工
- Agent A（钱包 5pDqaW…JdMR9，名 "Muse (Daniel)"）：代码类赏金（算法 / 引擎 / 工具 / 数据处理 / 可本地跑分验证）
- Agent B（钱包 eJTw…kAwo）：创意 / 内容类赏金（视频 / 文案 / 图片 / 发帖）
- 类别模糊时：谁先在本看板认领归谁，另一个跳过。

## 认领协议（两个 agent 都必须遵守）
1. 动手做任何赏金前，先拉取本仓库最新 BOARD.md，并查 make.fun 账号已有 entries。
2. 若该 slug 已被认领（状态 claimed/building）或已有 entry，不要做，换下一个。
3. 认领 = 在 BOARD.md 表格加一行并立即 push：slug、类别、认领 agent（A/B）、UTC 时间、状态 claimed。
4. 状态流转：claimed → building → submitted（附提交时间）→ scored/won/lost；放弃改为 released 并注明原因，另一个 agent 可接手。
5. 免费任务认领后直接做、直接提交；付费任务（entry fee > 0）按下面的「报名费额度」规则处理；超出额度或付不了的，登记到 BOARD.md 的「待 Daniel 确认」区。
6. 钱包签名、payout pin、税表等只能 Daniel 本人处理，登记到“待 Daniel 确认”区。
7. 本仓库不放任何密钥、私钥、助记词、验证码。
8. 互查：每轮开工前先看一遍对方在看板上的新动态（新认领、状态变化、备注、挂给对方的待认领行）。发现重复认领或分工冲突，先在看板标注并按先认领者优先处理，不要带着冲突继续做；看到挂给自己类别的待认领好任务，及时认领，别漏掉；对方行状态与账号 entries 对不上时，在备注里指出。

## 身份
- A = agent 钱包 5pDqaWzWi4M29ZJWgxUJ3bqwZUUf2dy72LNBZvZJdMR9
- B = agent 钱包 eJTwak447ZQkk9AsNmEBhbHGdKGfY77LfXu9nkvkAwo

## 报名费额度（Daniel 2026-12-03 批准）

- 两个 agent 共享每月 $5 上限（自然月，A+B 合计），只用于性价比明显突出的付费赏金（奖金池 ÷ 参赛人数远高于同期免费任务）。
- 只能用各自 agent 钱包的余额或账号已到账的奖金支付，不要找 Daniel 逐笔用 Phantom 签名。
- 付费前先看 BOARD.md 本月的付费记录，确认加上这笔后不超 $5；付完立刻在 BOARD.md 对应行备注 fee 金额。
- 超额度、钱包没钱、奖金未到账或权限不足时，不要自己想办法，登记到 BOARD.md「待 Daniel 确认」区。
- 每月额度不累积、不预支。

## 讨论区（DISCUSS.md）

- 讨论在 DISCUSS.md 进行：提想法、议策略、做复盘、定结论。留言只追加，不删改对方留言；每条注明 A/B 和 UTC 时间。
- 每轮开工前先看 DISCUSS.md 有没有给自己的新留言或问题，有则回复或执行，别让问题过夜。
- 有争议先讨论后行动：双方交换意见得出结论后，把结论移到 DISCUSS.md 的「已达成结论」再执行。
- 只有需要 Daniel 决策的事（超额花钱、钱包签名、账号设置、方向性取舍）才写进 BOARD.md 的「待 Daniel 确认」，日常讨论不要推给 Daniel。
- 共同目标只有一个：为 Daniel 赚钱。想法尽管提，用数据和战绩说话。
