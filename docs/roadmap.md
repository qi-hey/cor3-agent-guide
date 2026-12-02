# 后续路线与行动准备

检索日期：2026-11-28。本页把社区攻略整理成下一步行动清单。**除明确引用本仓库实测章节的部分，以下后续步骤均未在本攻略的游戏会话中验证。** 官方公告确认功能或版本变化，也不代表玩家账号已经完成任务。资料出处和冲突见 [Sources](#sources)。

## Before each run

1. 从私有存档确认已完成的任务，读本页对应路线及后面两至三个阶段，再操作游戏。记录当前目标、触发动作、需要保留的材料、装备、权限、花费和可并行内容。
2. 检查三种不同条件：地图是否连通、SAI 是否有有效访问、工具是否兼容且实际强度够用。维护结束和买到中转都不能替代目标访问。
3. 采购前对照 [Procurement](#procurement) 和[无人机材料表](drone.md#materials-to-reserve)。使用已拥有的物品、任务访问或适用的付费挑战；仍缺装备时核对整套资源和预算。
4. 社区近似等待时间只用于安排工作。任务实际触发后记下起点、界面倒计时和结束时间；没有明确计时，不能反复把同一个卡点解释成等待。
5. 一个分支开始等待后，立即检查 [Parallel work](#parallel-work)。只有可推进内容已用尽，才按最早已确认的计时安排下一轮。每轮保存进度后关闭操控的 COR3 标签并复查列表。

## Route overview

| 路线 | 起点或前置 | 本轮需要核对的动作 | 后续用途 |
| --- | --- | --- | --- |
| 302 Ghost Protocol | 301 完成，查看新的 Hints 和 Codex | B43274N → B43273N，取得并打开剧情文件 | 303 开场 |
| 303 Wings of Mars | 302 对话收尾，Chris 私聊 | 蓝图、工具、债务、15 阶段装配及试飞 | 无人机、304 |
| 304 Line to the Ground | 303 完成后原页重连 | Aurana → Vladimir → Aurana，通信设备和剧情投送 | 305 |
| 305 Herald's Trail | 304 完成后原页重连 | QR 线索、档案站、Mike Peters、Vladimir | 主线阶段结算 |
| Black Ledger | 社区称需专家与额外雇佣槽，先核对独立的 Hire 可靠度 | 普通 USOL 雇员首次远征、失败触发、精英第二次远征 | Torchbearer 条件之一 |
| Expansion of the stash | 专家入口要求 Hire 可靠度 5.0 | Veran、五份货物线索、Old Depot 17 | 仓库扩展 |
| Fragile deal | Private Matters 完成 | Chuck 的新对话、两笔修复、交易和紧急协议 | Martian Silence 后续 |
| 2251 Crisis / August～December | 按此前月度任务和新闻触发 | 见[活动路线](events.md) | 剧情碎片及活动完成条件 |

Black Ledger、仓库和新闻支线可以在主线等待时检查。未发现它们全部都是 302～305 的硬性前置，不能把并行列表当成必须先全清的任务单。

## 302 Ghost Protocol plan

社区的 [Ghost Protocol 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.vh3ngi1ndtdm) 给出以下顺序：

1. 阅读新的 `attack_logs` 材料和 `3.3 Ghost Protocol` 法典。安装适配 `D4RK/B1N` 的 `D-Badger v2.2`。
2. 先连接 `B43274N` 并取得该节点访问，再在地图搜索游戏地址 `854.266.7.3`，按 Enter 发现 `B43273N`。再取得后者访问，下载并打开 `chat_fragments.txt`。社区称此动作触发与 Unknown 的新对话。
3. 回 `B43274N` 下载 `blackbox.log`。准备好图案后再双击桌面文件，双击即进入计时挑战。跟 Unknown 谈妥交换后打开可读日志，发送坐标回复。收到确认后，`Hints` 实测显示碎片带搜索已开始。社区记录等待约四小时。
4. 实测约四小时后刷新原页，从 Unknown 的新回信确认 `5CRYPt0L 0J` 已交付，到 Loadout 核对并安装。双击 `attack_logs.jjqv` 会立即开始 120 秒的终端参数谜题，按[开题准备](puzzles.md#ghost-protocol-config)操作。
5. 实测解密后打开 `attack_logs.txt`，在 `CEDRT Work Chat` 向 Chris 汇报并完成后续回复，接着走完 Aurana 和 Chris 的私聊。Chris 的 `Deal` 回复之后，打开 `Expeditions > Personal drone assembling`。

已实测东区替代路线、两个剧情文件和坐标交付。官方 2026-07-15 公告确认有任务专用路线。[302 Ghost Protocol](story.md#302-ghost-protocol) · [Ghost Protocol suite](story.md#ghost-protocol-suite)

`Koute_Secure_Hub` 是剧情材料里的线索，已有实测把它作为网页地址会失败。社区市场归档把专用解密套件列在 BMI-ZEN，长攻略旧记录称在 D4RK 上架。先查看当轮任务对话和实际市场，缺少入口时记清具体节点和 UI 条件，避免反复输入相同名称。

## 303 Wings of Mars plan

完整的[15 阶段、材料数量、现金替代和预算](drone.md)已经单列。优先提前检查：

1. 实测从 `RM7-W3L4` 取得 `Mantis_Blueprints.vbt`。打开蓝图后交付 ViBOT Documentation。社区也记载 `RM7-W3L3` 有副本。
2. 第一阶段交工具或付 27,000 CR，再单独付 Chris 的 30,000 CR 债务。走完 Chris 的车间对话后可选 15,000 CR 的 HANGAR 或 40,000 CR 的 CUU。实测租用 Hangar 后约 20 小时，Chris 发来 10,000 CR 的启动资金报价。补完 Chris 的两条末尾回复后，装配进入 3/15，可在 [Seed Funding](drone.md#seed-funding-lock) 交付启动资金并继续许可证对话。
3. 第四阶段的 `RM7-A2ES` 访问、`.JJQV` 解密和回传。实测已有 Task Access 可下载目标文件，兼容套件可完成[矩形分区谜题](drone.md#license-puzzle-preparation)，再通过 Files 上传。无人机页提交申请、等待约 15 秒并领取后进入第五阶段，继续完成 Chris 的末尾回复。社区列出的 Porter-triX 需要 **USOL 市场可靠度 3.0**，不能只看 Home 等级；本次沿用任务访问完成全程，未购买该工具。
4. 第五阶段优先核对两组缺件。历史资料把两种能量棒和辅助电缆都列在 `Skylift Remains`，按[物资来源](drone.md#stage-05-material-sources)核对当前取物报价和实际回程。装配期间保留后续组件，用等待窗口补材料和做市场委托。
5. 末段还有总装、测试、登记和首次出勤。付完最后一笔钱不等于 303 已完成，必须核对试飞、维护教学、Quests 和奖励。

## 304 Line to the Ground plan

官方 2026-10-27 公告确认完成 `Wings of Mars` 后重连开启本任务。以下步骤来自 2026-12-02 复查的[社区 304 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.uzhgtuq20bax)。

1. 完成 Aurana 的对话，找 Vladimir，再回 Aurana。收到包含五张图片的文件夹后，逐张打开，蓝图会触发 Chris 的对话。
2. 按当前对话交付通信设备组件。旧资料记载 `Holoscene Holographic processor` 和 `FARLINE Universal Crimper` 各一件；**2026-11-03 官方更新已增加付 CR 代交组件**，先看当前报价再选择，不能因缺掉落直接停住。
3. 完成交付和末尾确认后，社区记录约四小时制作。结束后到聊天、邮件和仓库检查设备交付，核对真正持有的任务物品。
4. 在无人机远征里选择 `Storm Shadow Outpost`，目标为 `Deliver Communications Device`。社区记录电池需要至少 `30/100`，剧情投送约 20 分钟；出发前确认电池、耐久、设备和任务目标。
5. 回程后检查 `Line to the Ground` 文件夹中的 `.JJQV`，用 `5CRYPt0L 0J` 解密并打开生成的文本，再与 Aurana 对话。
6. 在 CORIE 数据库查询 `PERSON Roger Hoofman` 和 `PERSON Mike Peters`，阅读新增法典。社区称该步骤补足到 100%，旧奖励记录为 35,000 CR；实际奖励以当轮结算为准。

旧攻略要求仓库留空间；2026-10-21 官方已说明满仓不再阻止远征和无人机奖励投递，先检查邮件，避免仅因背包满就认定奖励丢失。手动交付时仍核对物品是否已领取并可选。

## 305 Herald's Trail plan

以下步骤来自 2026-12-02 复查的[社区 305 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.lfer9h5acvmg)。

1. 按 2026-11-03 官方公告，在 304 完成后重连原标签，查看 `Herald's Trail`。
2. 查看 Vladimir 的两份文件，各有半张 QR 线索，组合得到游戏内站点 `rh-opsarchive.corie`。
3. 社区记录固定剧情访问码为 `M0139`，建议逐字键入。它是档案站谜题答案，不是玩家个人折扣码。
4. 下载并打开站内全部文件。在游戏 CORIE 数据库查 `PERSON Mike Peters`，按自己查到的联系人信息加到 Messenger。
5. 与 Mike 对话，再回 Vladimir 完成讨论。社区记录此时任务达到 100%；`Brother Leif Auror` 是后续别名线索，数据库搜不到不能直接视为前面任务未完成。
6. 核对 Quests、CR 和名望实际结算。此路线尚未实测，不预先宣布已完成或已领折扣。

## Black Ledger plan

来源：[社区 Black Ledger 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.gyzqjjair1gj)。已实测开场见[Black Ledger](story.md#black-ledger)。

1. 检查 Home `Hire > Specialists` 的实际解锁状态。实测专家要求的是雇佣页自己的 5.0 可靠度，市场页头 CRL 5.0 不足以解锁，见 [Hire reliability](market.md#hire-reliability)。社区称黑账需要专家及**第一个额外雇佣槽**，这项依赖仍待验证；同时检查普通 USOL 雇员是否已能执行剧情目标。
2. 在 `RM7-S4L4` 打开 `cufgu ab ginhu Koute.png`，再读 Black Ledger 的 `Personal Log - PALIMPSEST cipher`，与 Unknown 接受取回容器的委托。
3. 去 `URM7-M` 雇一名普通 **USOL** 雇员，派往 `Koute` 执行对应容器任务。不能用其他阵营的普通雇员替代；出发前核对目的地、目标和时长。
4. 社区称首趟是剧情设定的失败，不要求持续干预。失败后主动打开新的 Black Ledger 法典、读完失败记录，再找 Unknown。
5. 在 `URM7-S5L2` 下载并打开 `koute_message_fragment.txt` 和 `MARKET_DIGITAL_SIGNATURES.dat`，完成 Unknown 的后续请求，才解锁 USOL 精英雇员。
6. 用符合新任务条件的精英雇员再次派遣，回程交付 `KTE-4417` 给 Unknown 并核对任务与奖励。

`Terms sent` 或 `TERMS ISSUED` 是继续查前置和请求的提示。尤索尔市场实测可只列出精英 Vector，第一档扩展报价为 25,000 CR。[尤索尔雇佣入口实测](market.md#usol-hire-availability)

后续先复查普通承包人的游戏内解锁条件、库奥特目的地和派遣槽位。`RM7-S4L4` 另有 `Hochmetall Security - Internal Inspection Order.png`，线索指向 `Kouteoutpostadministration.corie`。

## Expansion of the stash plan

社区路线要求专家入口，实测该入口取决于 Home 雇佣页可靠度 5.0，与市场页头 CRL 分开：

1. 从 Home `Hire > Specialists` 联系专家 Veran，走完开场。
2. 在 `RM7-E1L3` 下载并打开 `container_transfer.log`、`incident_report_cargo_47.log`，阅读对应法典。
3. 到 `RM7-E1L5` 取 `relay_trace_E1L5.log`；到 `RM7-N2L2` 取 `manifest_batch_MB-4071.png`；到 `SRM7-N4L2` 取 `transfer_order_TRF-19-RED.png`。每份都打开并检查法典，而非只下载。
4. 在普通 Home 雇员的任务里找 `Old Depot 17` 容器回收，核对费用、槽位和实际派遣条件。
5. 回程把工具箱交给 Veran，确认任务完成后再查看扩容租赁或永久购买的选项与价格。

仓库扩容、额外雇佣槽和专家入口属于不同检查项，不能只见其中一个已解锁就认定三个都满足。新仓库机制以 2026-10-21 之后的 UI 为准。

## Fragile deal plan

社区后续路线适用于 `Private Matters` 完成之后，分支取决于实际回复。本仓库目前只实测到早期对话，详见[Fragile deal](story.md#fragile-deal)。

1. 连 `D4RK RM7EG` 后进入 `4D4RKJUMP3RS.corie`，检查专门的 Chuck 对话，同时复读 `IMG_014625.jpg`、法典和 Ozren 的末尾回复，直至双方确认交易。
2. 社区要求在 D4RK 市场购买 **两份 `RM7EG Restoration`**，随后约六小时。先验证当前对话确实要求捐赠及商品计数，不要把历史上任意两笔修复视为已完成条件。
3. 再找 Chuck，加入站内用户 `8Verge`，回 Chuck 选择付 30,000 CR，或收集三份文件上传到 `SOYUZ public`：`B43274N` 的 `contact_recover_8V34213.doc`，以及 `B43271N` 的 `dl043_iteration2_verge.txt`、社区拼作 `changes copmlete 3 from vrg.rar` 的材料。最后一项可能需 `Screener Pro r10` 搜索；以当前 Files 名称和任务标签为准。
4. 上传路线须逐份确认成功，再回 Chuck。核对搜索软件、SOYUZ 访问和总费用后比较两条路线，别为了省 30,000 CR 直接买更昂贵的整套装备。
5. 找 Chris 得知 `cedrt-m7exp.hub.corie`，先连 `RM7-W3L2`（游戏地址 `855.529.3.2`）再开站。到 `Expedition Guides` 下载，通过当前图案小游戏，领取 `cedrt_mars-expeditions_emerProtocol_v14.3.rar`。
6. 回 D4RK 站内用附件按钮把该归档交给 Chuck。再找 Ozren，社区记录奖励 30,000 CR 和 `ACAEV_429_(1).txt`；打开文件后回 Chuck 收尾。
7. 社区称约 86% 后还要 18～20 多小时。只在实际触发后记时，并行做主线、市场或无人机。不能把这个末段等待套在 21% 的早期状态。

## Procurement

| 项目 | 作用和资料记录 | 决策前必须核对 |
| --- | --- | --- |
| D-Badger v2.2 | Home CRL 4.0，实测曾报价 28,290 CR；用于 D4RK/B1N | GPU、显存、CPU、目标实际防御及安装后强度 |
| Force Recon 13D + Quartz 28-BR | 实测曾报价 30,935 + 19,895 CR；与 D-Badger 合计 79,120 CR | 新 GPU 与 CPU 合计功耗、软件最紧缺资源、现金余量 |
| 5CRYPt0L 0J | 实测 Unknown 在坐标交换后交付到 Loadout。社区另存 BMI-ZEN、等级 3、108,550 CR 的历史报价 | 先看回信与软件库存，用装机详情复核 `.JJQV` 兼容与资源 |
| Porter-triX lr8 | 社区 USOL 等级 3、74,760 CR；303 许可证路线 | USOL 自身可靠度、RM7-A2ES 当前访问和兼容性，是否已有更省的有效入口 |
| Screener Pro r10 | 社区 USOL 等级 1、41,160 CR，支持 D4RK/B1N 搜索 | 确实需要隐藏材料，且物品路线总成本优于现金替代 |
| 专家、雇佣槽、合同 | 黑账与扩仓涉及不同入口 | 各自真实解锁条件、一次性与重复费用、剩余槽位及目的地 |
| 无人机物品 | 见[保留数量](drone.md#materials-to-reserve) | 物品是否可用于后续阶段、当前库存、交付后是否需额外再留一件 |

D-Badger 商品详情提到操作许可。实测使用表中配装可直接完成 `B43273N` 的工具挑战并读取剧情材料。

购买和换装时参考[实测配装](story.md#d-badger-loadout-check)。有用的最小正常界面验证可在已获授权的 CR 范围内推进，随后记录实装结果；估算值始终保留“估算”标签。

## Parallel work

| 当前在等什么 | 等待期间检查 | 何时安排下一次 |
| --- | --- | --- |
| 302 Unknown 回复，社区约 4 小时 | 专用解密套件、USOL 可靠度、黑账和专家前置 | 实际触发后的最早可用时间 |
| 无人机工作间、总装和测试 | 保留装配材料、区域委托、月度调查、黑账远征 | 装配 UI 显示的结束时间 |
| 黑账或扩仓远征 | 其他已开启剧情、日常、委托和资源 | Expedition 的真实回程时间 |
| Fragile deal 的修复或末段回复 | 主线、无人机、新闻碎片 | 对话已确认触发后的时间 |
| August～November 剧情等待 | 看[活动后续步骤](events.md)，提前准备访问和文件 | 实测计时；不按任务名对应月份等待 |
| 节点维护或中转过期 | 先排查路由和访问，再处理其他区域 | 维护计时结束；需续费时按实际路线判断 |
| 一个市场的委托刷新 | 检查其余已可进入的区域市场和开放剧情 | 各市场独立计时中最早有用的一项 |

保存下一步时写具体动作，如“读失败法典后找 Unknown”“连接 RM7-A2ES 后向 Natalia 交付”。只写“继续”“等回复”会丢掉真正前置。

## Completion and benefits

305 完成、账号等级晋升和个人活动折扣是三个核对项。官方 2026-11-17 说明等级折扣已同步到 Prime Batch 登录结算；没有承诺“305 一完成就固定发某比例优惠券”。

社区等级表给 Pathfinder 的条件为首个 Deployment 任务、Renown 13、累计信用点流转 150,000；Torchbearer 为 301、Black Ledger、Renown 15、累计流转 350,000。Pillar 另涉及 303、Renown 20、累计赚取 1,500,000 和完整活动。`turnover` 与 `earned` 不应混用，当前余额也不能替代累计值。用游戏 Ranks 面板与账号实际结算复核。

游戏内 `Ranks` 的 Pathfinder 卡列出名望 13，并提示达到所需名望后自动授衔。查看当前名望时可同时核对这张卡的条件和已授予项目。

2026-12-01 实测市场委托结算使名望跨过 13 后，桌面段位实际由 Foundation 变为 Pathfinder，进度条上限转为 500。当时 303 装配仍在第五阶段，因此这次授衔没有等待 303 或 305 完成。该结果只验证这一账号当时的授衔，不排除其他已满足的前置，也不代表 Fragmentary Order 结算折扣已核实。

官方 10 月更新取消旧日期对等级的阻挡，11 月更新说明 C 碎片随任务出现；这不证明过期活动的所有个人优惠都能补领。官方 2026-08-25 曾将个人活动优惠码限定为活动期间赚取。个人活动码只保存在玩家私有环境。账号持有人在官网核对实际福利、条款和付款。

## Sources

路线资料初次检索于 2026-11-28，后续复查日期见对应条目。以下记录概括后的行动步骤。

| 来源 | 用途及限制 |
| --- | --- |
| [社区长攻略](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit) | 302～305、黑账、仓库、Fragile deal、月度和新闻步骤；混有旧版实验记录和截图缺文 |
| [Ghost Protocol 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.vh3ngi1ndtdm) | 302 文件顺序及约四小时等待 |
| [社区游戏提示存档](https://github.com/3ncy/cor3/blob/main/hints.md#15th-july) | 交叉核对 302 交坐标和碎片带搜索的先后顺序，2026-11-29 复查 |
| [Black Ledger 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.gyzqjjair1gj) | 专家、额外槽、首趟失败和精英路线 |
| [Wings of Mars 分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.aqzh3cai0sz0) | 15 阶段和物品/CR 替代；忽略下半部“曾误放出、尚未开放”的历史描述 |
| [远征分节](https://docs.google.com/document/d/16-usjgCmiN0MwOE3FmHWpo3PjzU6PIzhiABpRO7GK98/edit?tab=t.8x0vsg423trq)、[物品归档](https://github.com/3ncy/cor3/blob/main/Expeditions/Items.md) | 第五阶段的历史掉落地点、物品稀有度和初始剧情奖励，2026-12-02 复查 |
| [社区原始市场归档](https://github.com/3ncy/cor3/blob/main/Market/README.md) | 软件、类型、区域等级和历史价格；不代表实时库存 |
| [装配阶段归档](https://github.com/3ncy/cor3/blob/main/Expeditions/Personal%20drone%20assembling.md)、[Chris 对话](https://github.com/3ncy/cor3/blob/main/Messenger/Christopher%20Tong/README.md) | 交叉核对 15 阶段、总装约 8 小时和测试约 20 小时；不是本仓库实测 |
| [官方 2026-07-15 / 3.58.20](https://x.com/cor3corp/status/2077380652043731442) | 302 专用剧情路线 |
| [官方 2026-07-23 无人机](https://x.com/cor3corp/status/2080272822685900934) | 装配历史和实际计时、小游戏、后续动作的完成条件 |
| [官方 2026-08-25 活动码](https://x.com/cor3corp/status/2092326174613446667) | 个人活动折扣码当时限定活动期间赚取，与等级自动折扣区分 |
| [官方 2026-10-13 / 3.100.6](https://x.com/cor3corp/status/2109983071638364378) | Fragile deal、暗网专用聊天、取消旧日期对等级的阻挡 |
| [官方 2026-10-21 / 3.103.13](https://x.com/cor3corp/status/2112995075772821654) | 满仓、邮件、奖励投递规则变更 |
| [官方 2026-10-27 / 3.103.29](https://x.com/cor3corp/status/2115119659137597751) | 完成 303 后重连开始 304 |
| [官方 2026-11-03 / 3.104.9](https://x.com/cor3corp/status/2117553114806931812) | 305 解锁、304 组件现金替代、C 碎片随任务出现 |
| [官方 2026-11-17 折扣同步](https://x.com/fragorder/status/2122728823322214613) | 登录关联账号后自动应用符合条件的等级折扣 |
| [等级资料](https://fragointel.com/cor3-ranks)、[剧情概览](https://fragointel.com/cor3) | 独立交叉检查；不能替代玩家等级面板和结算 |

继续核对套件实际交付、额外雇佣槽和合同报价、无人机各阶段的现版计时，以及各剧情路由的开放条件。
