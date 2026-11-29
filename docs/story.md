# 剧情任务

建议先从桌面底部的 Notifications 打开 Quests，阅读当前任务的 Hints。下面的节点和地址均属于 COR3 游戏地图。

## Onboarding

已完成教程。用 Quests 面板的完成状态核对，成就可作为补充。选择 Deployment 后，游戏内 Information Note 说明早期 Act 在这个模式下不可用。`Restore` 会重置进度，掉线时优先使用 `Retry`。

## Byte and TX-71

1. 在 Raid Archive 核对 Byte 的取回任务已完成。
2. 按剧情提示付尾款，背包应收到 `TX-71`。一次实测的尾款为 4,800 CR，付款前核对自己的报价。
3. 回 Messenger 完成 Aurana 的后续对话。先核对剧情是否还需要额外远征，再花 CR 雇人。

## 301 Broken server

1. 打开 Messenger 的 **CEDRT Work Chat** 群聊，接受检查 `855.529.2.2` 的安排。Christopher 的私聊里有独立的 June 活动线索。
2. 在 Network Map 连接 `RM7-E2L2`，打开 SAI 的 `Task Access`。进入 Files 或 Logs 后给文件列表留出加载时间。
3. 下载并解开 `connection_logs_recovered.eb52x`。用解码结果确认目标为 `855.529.4.22`。
4. 沿游戏地图依次连接 `RM7-N2ECP`、`RM7-N2L2`、`RM7-N2L3`。每跳先核对地图连通状态，地图连通即可继续下一跳。
5. 在 `RM7-N2L3` 连通后，把 `855.529.4.22` 完整填入地图搜索框并按 Enter。打开发现的 `EM[undefined]` 的 SAI，等 Messenger 出现 Unknown User，完成首次对话。

6. 按 `Nutcracker delivery` 完成交易、确认剧情访问并收集两份文件。回 `CEDRT Work Chat` 发送附带 `attack_logs.log` 的报告，直到游戏提示联系 Aurana。
7. 在 Messenger 向 Aurana 汇报，发送她的最后一条可选回复。实测游戏随后将桌面文件更新为 `attack_logs.jjqv`，Quests 中 `Broken server` 和 `A deal with the unknown` 都显示完成。

若点工作群后右侧仍停在 Unknown User，可先切到 Aurana，再点工作群。实测切换成功后，报告选项在群聊底部显示。

## A deal with the unknown

Unknown User 在首次对话提出交换条件。游戏内防火墙需要带至少一年订阅。下文记录了 `Nutcracker` 的购买和交付。

任务提示还列出另一个游戏内选项，即通过配装取得该节点的 SAI 访问。`RE-nova v3.0` 曾在市场显示兼容 EMERMODE，CRL 2.0 时的一次报价为 15,755 CR。购买前核对兼容性和实际可装配强度，安装后再检查能否满足界面的 15 点防御要求。配装路线仍待验证。

`RE-nova v3.0` 的商品详情显示内存容量基础消耗 2.2 TB、最低 4.3 TB、最高 5.5 TB。一次检查中，现装的 `Emerald H2S9` 只有 4 TB，市场中的 6 TB `Emerald H3S12` 报价 11,385 CR。也要核对 CPU、GPU、电源和其他资源。

商品详情的 GPU 算力最低值为 0.85 PFLOPS，显存最低值为 0.4 TB。实测 `UNO 6.651`、`OmniPix 23.2` 和 6 TB `Emerald H3S12` 可以安装 RE-nova，装机后入侵强度为 12，搜索强度为 7。目标节点仍显示 15 点防御并禁用登录。仅更换这款内存和软件不足以走通 301 的这条路线。比较新 GPU 前也要核对电源，实测整机已用满 2 kW。

在 `Loadout > 更换` 核对备件时，`M-Mate J12-40` 的最高频率为 7.2 GHz，低于 RE-nova 的 11.2 GHz 基础需求。`UNO 6.651` 的 0.8 kW 与市场 `Force Recon 13D` 的 1.6 kW 合计需要 2.4 kW。准备这套配装时应连同电源一起核算，装机后的强度仍待实测。

## Nutcracker market listing

实测从 `Home Market > File` 以 28,750 CR 买到 `Nutcracker`，要求 CRL 1.0，当时库存 1 件。购买确认窗标明一年期安全订阅。确认后核对余额和商品状态。每次购买前重新检查当前报价与库存。

## Nutcracker delivery

在 `Messenger > Unknown User` 选择附带 `Nutcracker` 的回复。等对方确认授予访问，再点对话末尾的确认回复。实测发送这条回复后，游戏才弹出获得 `EM[UNDEFINED]` 访问的提示。回游戏地图连接该节点，打开 SAI 并选择「任务访问」。实测可进入文件列表。

末尾确认回复发送前，任务面板实测显示 50%，目标 SAI 显示暂无有效访问。当 `RM7-E1L3` 处于维护时，连接 `RM7-N2ECP` 和直接连接剧情节点均报无可用路径。可用游戏地图的维护倒计时确定何时重查连接。

在该节点的 `Files` 下载 `attack_logs.log` 和 `ad_note.png`，在游戏桌面核对两份文件。实测两份材料齐全后，游戏会提示回 `CEDRT Work Chat` 提交。按 301 步骤继续完成两次汇报。[社区 Act 3 攻略](https://mrsouer.com/guides/cor3/cor3-act-3)

## 302 Ghost Protocol

301 完成后，从 `Notifications > Hints` 查看 `B43273N` 的 `chat_fragments.txt` 和 `5CRYPt0L 0J` 线索。展开 `Codex > Entry 3: The Way > 3.3: Ghost Protocol`，打开 `Personal Log` 核对 `.JJQV` 文件需要专用解密套件。

实测先连接 `B43274N`，再在游戏地图搜索 `854.266.7.3`，可发现 `B43273N`。节点显示在线、类型 `D4RK/B1N`、防御 12。复查时 `D4RK RM7EG` 和 `B43274N` 都可连通，连接 `B43273N` 仍报无可用路径。`B43274N` 的 SAI 显示暂无有效访问。[社区地图存档](https://github.com/3ncy/cor3/blob/main/Network%20map/README.md)

2026 年 7 月 15 日的更新公告提到 `Ghost Protocol` 有专用路线。实测将 `Private Matters` 推进到 40%，在 `B43274N` 和 `B43271N` 取得访问并打开合并后的图像之后，从 `B43274N` 再连 `B43273N` 成功。可用同一顺序复查先前报无路由的节点。此时目标 SAI 显示 12 点防御，暂无有效访问，登录后的文件领取仍待验证。[CORE Corp. 更新公告](https://x.com/cor3corp/status/2077380652043731442)

已有 `RM7-E1SCP Transit` 时，也可按 [D4RK via RM7-E1SCP](#d4rk-via-rm7-e1scp) 复查连通性和目标访问权限。

后续实测 `D4RK RM7EG` 维护期间，可以走东区支路：`RM7-E1L5 → RM7-E1L2CT → B43271N → B43274N → B43273N`。关键是先取得并**登录上游 SAI 的有效访问**。实测用升级后 15 点 Porter 在 `RM7-E1L2CT` 打开「简单解密」，点「解密」后获得工具访问，再选中该访问并登录。随后复用 `B43271N`、`B43274N` 已有的 By Hack 访问，分别登录，最终连通目标。不能只见父节点地图已连接就假定可继续向下游转接。

在 `B43273N` 用实装强度 23 的 `D-Badger v2.2` 通过三组图案，选择新访问进入 `Files`。下载并在桌面打开 `chat_fragments.txt`，再到 Messenger 选择 `Unknown` 继续强力解密套件的对话。

## Ghost Protocol suite

社区归档的 `chat_fragments.txt` 指向游戏节点 `Koute_Secure_Hub`。将节点名直接填入游戏 Browser，实测显示页面未找到。在 Network Map 搜索 `Koute Secure Hub` 时返回 `0/0`。[剧情材料存档](https://github.com/3ncy/cor3/blob/main/chat_fragments.txt)

社区归档的 Personal Log 记录了下载并打开 `chat_fragments.txt` 后出现的线索，可据此检查 Codex 是否更新，以及 Palimpsest 是否提供后续对话。[个人日志存档](https://github.com/3ncy/cor3/blob/main/Codex/Entry%203%20The%20Way/Personal%20Log.md)

1. 与 `Unknown` 确认需要 `5CRYPt0L 0J`。回 `B43274N` 复用有效访问，从 `Files` 下载 `blackbox.log`。
2. 在桌面双击 `blackbox.log` 前做好图案准备。实测双击立即开始计时，成功时事件记录出现 `3/3`，可读日志在前台打开。用本轮倒计时判断剩余时间。
3. 回 `Unknown` 完成交换对话。若已提前解密，谈妥交换后再次打开已解密的 `blackbox.log`。实测此时出现「我找到坐标了」的回复。
4. 发送坐标回复后核对 `Unknown` 收件及 `Notifications > Hints`。实测提示帕林普塞斯特开始搜索碎片带。把这条提示的时间作为起点，约四小时来自社区，游戏提示只显示了正在搜索。[社区提示存档](https://github.com/3ncy/cor3/blob/main/hints.md#15th-july)

一次实测交坐标约四小时后，在原标签刷新并重开 Unknown 的 Messenger 对话，看到套件交付确认。`5CRYPt0L 0J` 已出现在 `Loadout` 软件列表，剧情交付这一件无需采购。社区目录另有 `BMI-ZEN` 的历史市场记录。[社区软件目录](https://github.com/3ncy/cor3/blob/main/Market/README.md#decrypt)

## Ghost Protocol attack logs

实测关机卸下 Porter-lite，再装 `5CRYPt0L 0J`。以 `UNO 6.651`、`Force Recon 13D`、6 TB `Emerald H3S12` 与 `Quartz 28-BR` 启动，界面显示解密强度 `14/46`。这套装机可打开剧情文件的挑战。

双击 `attack_logs.jjqv` **立即启动 120 秒、4 次提交的终端参数谜题**。开题前准备[候选清单和提交方法](puzzles.md#ghost-protocol-config)。一次超时后挑战窗自动关闭，再打开文件短暂显示 `ACCESS TEMPORARILY LOCKED` 和重试倒计时。按当轮倒计时重试。

实测通过后，桌面的 `attack_logs.jjqv` 转为 `attack_logs.txt`。打开它，再到 `CEDRT Work Chat` 完成报告和后续回复。等群聊回复走完，转到 Aurana 私聊讨论无人机，然后在 Chris 私聊完成对话并选择 `Deal`。有些回复延迟出现，可以等消息更新再切换对话。

本次主线对话期间到账 35,000 CR。收尾后 `Expeditions` 出现 `Personal drone assembling`，选择 `Start assembling` 进入 303 的第一阶段。[303 装配](drone.md#303-wings-of-mars)

## Private Matters

1. 在 `RM7-N2ECP` 的游戏内 ICE WALL 完成图案挑战后，打开 SAI，阅读与 Ozren Navratil 有关的 Valeriani 文件。按文件里的游戏内联系人加入 Messenger，完成开场对话会推进到 20%。
2. 按 [Paid ICE WALL](market.md#paid-ice-wall) 在 `RM7-S4WCP` 取得有效访问。从 `Files` 下载标有 `QUEST_RELATED` 的 `message_4237122_secured.eb54x`，在游戏桌面打开。
3. 显示加密强度 24 且当前解密工具不兼容时，实测可从文件窗的 `Force hack` 开启 500 CR 的[终端参数谜题](puzzles.md#terminal-configuration)。通过后桌面生成 `.dat`，并提示可联系 Ozren。
4. 回 Messenger 完成关于 Garrett Sloan 的回复，继续直到接受他的委托。实测收到 10,000 CR，任务推进到 33%。法典中的后续线索指向游戏内的 4D4RK。
5. 在 `B43274N` 和 `B43271N` 的 SAI 复查挑战。实测这次分别报价 1,000 CR 和 1,200 CR。通过 ICE WALL 后，选中新增访问并登录，在两个节点的 `Files` 分别取得 `d4_CTF_lott0792_p2.vrnm` 和 `d4_CTF_lott0792_p1.vrnm`。
6. 在游戏桌面打开任一分片，确认提示已收集所有文件，再点「合并」。打开生成的 `d4_CTF_lott0792.png`。实测图像提供 `4D4RKJUMP3RS.corie`，任务推进到 40%。继续按 [Private Matters chat](#private-matters-chat) 进入剧情站。

打开图像后可在 `法典 > 火星的沉默 > 1：私事` 阅读 ChuckTheFerry 的个人日志。日志提示还需确定该站点的托管节点。实测连接已取得访问的 `B43271N` 后，在游戏 Browser 输入完整站名仍显示「网关超时」。在 Network Map 搜索该站名返回 `0/0`。

游戏 Browser 的地址栏可能保留初始的 `CORIE` 并把输入接在后面。提交前检查地址栏，遇到多余的前缀可按 `Home` 定位并用 `Delete` 删掉。连接 `B43274N` 和 `B43273N` 后，实测提交完整的 `https://4D4RKJUMP3RS.corie` 仍显示「网关超时」。

Messenger 内的 CORIE 数据库支持 `PERSON 名 姓` 查询。实测 `PERSON Garrett Sloan` 返回无匹配，`RM7-S4WCP` 的剧情文件可推进调查。

## Private Matters chat

1. 在游戏地图连接 `D4RK RM7EG`，再在 COR3 自带 Browser 打开 `https://4D4RKJUMP3RS.corie`。实测该节点能打开 `Sign Up` 页面。地址栏保留 `CORIE` 前缀时，先删掉多余前缀再提交。
2. 在游戏剧情表单设置昵称，填当前角色的 `FREEL ID`。提交后从游戏内 Messenger 读取六位验证码，回剧情页面填写并点 `Submit`。
3. 在站内搜索框搜索 `ChuckTheFerry`。实测首次进入时右侧虽有他的名字，仍显示 `No chat`。点搜索按钮使对话出现在 `Last chats`，再选中该条目。
4. 按剧情回复接受收集五份 CEDRT 节点记录的委托。实测对话出现 `Attach file`，`Notifications > Quests` 显示 `Private Matters` 67%。继续按 [Private Matters evidence](#private-matters-evidence) 收集和交付。

`Notifications > Hints` 指定在 `CEDRT public` 或 `CEDRT private` 节点使用带搜索强度的软件，点 `Search for valuables`。下载并打开找到的文件，识别 `Crime evidence`、`Offence planning`、`Illegal activity` 或 `COR3 protocol violation` 标签。

## Private Matters evidence

1. 在 `Home Market > Software` 查看 `Seeker-IV v0.6`。实测报价 10,580 CR、要求 CRL 1.0，兼容 `CEDRT public` 和 `CEDRT private`。按商品详情核对装机条件。用 `UNO 6.651`、`OmniPix 23.2` 和 6 TB `Emerald H3S12` 装机后，`RM7-E1L3` 的 SAI 实测显示 12 点搜索强度。
2. 用现有游戏访问登录，进 `Files` 点 `Search for valuables`。实测 `RM7-E1L3` 和 `RM7-E1L5` 均有结果。逐笔点下载并在游戏 Downloads 核对文件。实测换装 `RE-nova v3.0` 后，`RM7-E1L3` 的搜索工具栏仍显示 0。
3. 在游戏 Downloads 打开文件，检查 `SOURCE` 和 `INFO TAG`。实测从 `RM7-E1L3`、`RM7-E1L5` 和 `RM7-S4L1` 凑齐五份材料。生成的文件名按本轮服务器显示。结果窗点下载后，若 Downloads 缺文件，可回同一节点的 `Files` 用该行下载按钮重新取文件。
4. 连回 `D4RK RM7EG`，打开站内 ChuckTheFerry 的对话。每次用 `Attach file > Downloads` 选一份合格材料，点 `Attach` 并等对方回复。实测五份均被接收，对方发来 `Svyaz_PTLS2_LUCh.jpg`。点击 `Open` 查看图片，确认法典更新及任务面板的 73%。

## Private Matters satellite

1. 在 `Codex > Martian Silence > Private Matters` 查看个人日志。回 `Messenger > Ozren Navratil` 提出火星通信方案，走完关于 Urizen 的对话。实测任务进度为 80%。
2. 回 4D4RK 站内找 ChuckTheFerry，询问待售卫星的识别标记，选择 `Deal`。实测个人日志更新为 `Waiting on ChuckTheFerry`，任务进度为 87%。后续回复需在站内对话复查。
3. 收到拾荒者回信后继续对话。实测 Chuck 提供 `Urizen Type B 2.317082`，打开新附件 `IMG_014625.jpg` 会更新法典。继续问交易条件，再回信使向 Ozren 汇报。
4. 向 Ozren 解释需要请地面技术员提取数据，以及拾荒者要求用情报交换。接受敲定交易的委托后，任务面板实测《私事》完成，`Fragile deal` 开放。

卫星节点的连接与文件检查见 [RM7-ST/A-S4 route](#rm7-sta-s4-route)。

## Fragile deal

完成《私事》后的首次检查显示 21%。已确认 Ozren 同意准备情报，并要求玩家与 ChuckTheFerry 敲定交易。法典里的「2：脆弱交易」个人日志会确认交易已获批准。再次打开 Chuck 的对话时，本次尚无新的回复选项。

复查时任务面板显示 29%。连通 `D4RK RM7EG` 后，通过游戏浏览器的书签进入 `4D4RK JUMP3RS.net`，再选左侧 `ChuckTheFerry` 才会显示对话。该进度下实测可查看旧附件和成交消息。复查对话和个人日志时，尚未出现修复要求或倒计时。

游戏地址栏出现「页面未找到」时，保持 `D4RK RM7EG` 连通，点 `4D4RK JUMP3RS.net` 书签即可重新打开本站内对话。

社区后续的两笔修复、六小时等待、30,000 CR 或文件分支、紧急协议交付与末段等待见[Fragile deal plan](roadmap.md#fragile-deal-plan)。这些步骤仍待实测，不把末段等待套在当前早期进度上。

## RM7-ST/A-S4 route

1. 在 `Home Market > Access` 核对已有的 `RM7-E1SCP Transit` 显示「已激活」。南区 `RM7-S4L4` 维护结束后，实测连通该节点，再连接 `RM7-ST/A-S4`。同次 `RM7-E1L5` 已连通，`RM7-E1SCP` 显示维护。
2. 在卫星节点的 SAI 选择已有的 `By Hack` 访问并登录，等摘要加载后打开 `Files`。实测可以看到普通文件。
3. 检查 ChuckTheFerry 的对话是否更新。实测在最后一条仍为 `Deal` 时，文件列表没有卫星剧情附件，《私事》显示 87%。

## June

1. 从桌面的 `Chris_Tong_Intel` 打开 `Forum_Screenshot.png`，核对游戏的法典更新通知。
2. 在 COR3 自带的 Browser 打开 `CiTo16 Drone Files` 书签，对照截图的仓储线索。实测 `KRVA_BB.eb52x` 的下载按钮可用，其余三项灰显。先在游戏桌面核对是否已经有 `KRVA_BB.png`。
3. 在游戏桌面双击 `KRVA_BB.png`。实测弹出法典更新通知，`法典 > 第3条：路 > 3.1：回到原点` 可看到「KRVA_BB 项目文件」。图片的「信息」面板可核对来源 `RM7-E1L2CT`。回 Quests 查看，June 仍为 70%，后续触发条件待验证。

`RM7-E1L2CT` 的 SAI 实测为 7 点防御。选择已有的「通过工具授予」访问后，在 `Files` 可以找回 Christopher Tong 的邮件、板卡资料和 Mantis 图片。复查这些线索后，June 仍显示 70%。

从 70% 继续推进时，见 [June media reader](#june-media-reader)。

## June media reader

1. 连接 `RM7-S4L2`，在 SAI 选择已生效的 `By Hack` 访问并登录。到 `Files` 下载 `USSDP-V1250_Rep.AD64`。
2. 在游戏桌面双击文件。文件从桌面消失时，到 `MR-7 Media Reader 78x` 核对 `USSDP-V1250_Rep` 是否已加入可选磁盘。
3. 用 `Next disk` 选中新盘，点 `Insert USSDP-V1250_Rep`，再双击文件列表中的 `USSDP-V1250_Rep.AD64`。实测打开片段时间线，`C1` 显示 `MQ-01 — June`，任务面板显示 80%。

[社区提示存档](https://github.com/3ncy/cor3/blob/main/hints.md#june-quest)

## July

1. 任务面板显示 June 完成后，实测 July 已开放。到 `Codex > Entry 3: The Way > 2251 Crisis / July` 阅读个人日志。
2. 在 Messenger 找 Christopher Tong，完成关于调查和地面联络人的对话，再向 Aurana Strogova 汇报录音。实测 July 到 38%，提示再次联系 Chris。
3. 回 Chris 的对话选择 `Any luck?`，走完关于 Natalia Gromova 的回复。实测 July 到 50%。`Notifications > Hints` 指向 CEDRT 人员备份。继续按 [July personnel backup](#july-personnel-backup) 取档案。
4. 档案读完后，在信使检查 Christopher Tong 的平板信使进展。收到新消息后询问他需要什么，再接受卫星侦察请求。实测 July 标为完成，`August` 开放。

## July personnel backup

1. 在游戏地图连接 `RM7-N1L1`。实测 SAI 显示防御 13，提供 1,000 CR 的[付费图案挑战](market.md#paid-ice-wall)。通过后选新增的游戏访问，在 `Files` 下载 `cedrt-ddab-bckp213451.cr3z`。
2. 在游戏桌面双击归档，打开生成的 `CEDRT Doissers` 文件夹。实测解出 20 个条目，July 推进到 63%。[社区提示档案](https://github.com/3ncy/cor3/blob/main/hints.md#2-september)
3. 打开 `.ab52p` 文件，查看 `INFO TAG`。本次十个加密文件中有五个标记 `QUEST_RELATED`，另五个标记 `CORRUPTED`。优先解密与任务有关的文件。实测加密强度 15，装配后的 `Cypher+ v1.4` 显示解密强度 20。
4. 本次 `2b4d6e8f1a3c5b7d9e2f4a6c8e0b2d.ab52p` 通过三轮图案后生成 `Doisser Natalia Gromova.docx`。打开它，实测 July 到 75%，提示等待平板送达，面板未显示具体时间。

社区记录曾把 `c0e2b4d6f8a0c2b4d6e8f1a3c5b7d.ab52p` 与 Natalia 的档案关联。本次同名条目显示已损坏。先看本轮文件的实际标签，再决定解密目标。[社区文件索引](https://github.com/3ncy/cor3/blob/main/CEDRT%20Doissers/c0e2b4d6f8a0c2b4d6e8f1a3c5b7d.ab52p.md)

## August

1. Christopher Tong 的新对话给出游戏内地址 `855.529.2.04`。按 [RM7-ST/A-S4 route](#rm7-sta-s4-route) 连接节点，选择已有的游戏访问进入。实测任务面板初始为 14%。
2. 在 `Files` 下载两份 `auto_control` 监控图像，等各自出现在游戏桌面再打开。实测分别推进到 29% 和 36%。
3. 查看更新后的八月个人日志，回信使将情况告知 Christopher Tong。走完对话后实测 43%，等待信使后续消息。

## August tablet

1. 在信使收到 Christopher Tong 确认平板已交给 Natalia Gromova 的消息后，询问下一步。实测他会发来推荐信、平板的游戏内地址和 Natalia 的联系人编号。完成该段对话后，任务面板显示 50%。
2. 在 Network Map 搜索对话给出的 `855.529.8.2` 并按 Enter，实测定位到 `RM7-A2ES`，类型为 `CEDRT private`，显示 20 点防御。
3. 回复 Christopher Tong 对话末尾的确认选项后，实测提示面板显示「下一步尚不可用」。当时已连通 `RM7-W3NCP`，连接 `RM7-A2ES` 仍提示「无可用路径」。后续按当前游戏提示核对路由和权限。
4. 后续实测打开推荐信，August 到 57%。用强度 15 的 Porter-lite r4 通过 `RM7-W3NCP` 的图案挑战，选中新增访问并登录。再从地图连接 `RM7-A2ES` 成功。
5. 保持 `RM7-A2ES` 连接，在 Messenger 逐字键入 Christopher Tong 给出的编号。确认终端显示输入且「添加」变为可用后提交。打开 Natalia Gromova 的对话，发完当前所有回复。实测 August 到 71%，她说会联系地面朋友并回复。

6. 走完开场后复查 `RM7-W3NCP > Files`。实测可复用已有访问并下载 `cedrt-ddab-bckp201751.cr3z`。双击游戏桌面的归档解包，核对生成的 `CEDRT Expedition Check` 文件夹。
7. 连回 `RM7-A2ES` 并打开 Natalia 对话。归档解包后，79% 时的 20 个附件出现在「选择回复」区。点击该回复，等交付消息进入聊天记录，再到 `Notifications > Quests` 确认 August 已到 86%。
8. Natalia 回信后，依次选择询问新消息及后续回复。实测走完该段对话后，August 显示 `DONE`，September 开放且显示 11%。[后续准备](events.md#september-plan)

## Black Ledger

专家、额外雇佣槽、首趟失败后的法典触发与精英远征完整准备见[Black Ledger plan](roadmap.md#black-ledger-plan)。下文保留已实测结果。

1. 连上 `RM7-S4L4`，用有效的游戏内 SAI 访问打开 Files。下载并打开 `cufgu ab ginhu Koute.png`。
2. 到 `法典 > 第3条：路 > 黑账` 展开文件夹，打开「个人日志——帕林普塞斯特密码」。回 Messenger 选择新出现的 `Unknown`，走完对话。实测这一段将黑账从 10% 推进到 40%。
3. 对话要求从尤索尔市场雇用符合条件的承包人，前往库奥特站取回装有记录仪的货箱。

激活南区中转后，实测从 `RM7-E1SCP` 经 `RM7-S4L2`、`RM7-S4L3`、`URM7-S5L2` 连到 `URM7-M`。连通后点地图面板右下角的箱子图标可打开尤索尔市场。实测 `Hire` 列出 Vector，状态为「已发出条款」，需要完成其请求。具体雇用和交付仍待验证。

另一次 `RM7-S4L3` 连接失败后，从已连通的南区继续选择 `URM7-S5L2` 与 `URM7-M`，实测两者均连通，区域市场可正常打开。

同一游戏地图还可连接 `URM7-H`，并发现 `URM7-W4L2`、`UPRM7-S3L2` 和 `URRM7`。`URM7-H` 的「登录」打开 SAI，实测显示 24 点防御且暂无有效访问。

## D4RK route

南区中转生效后，实测依次连接 `RM7-E1SCP`、`RM7-S4L3`、`URM7-S5L2`、`URM7-H`、`URM7-W4L2`、`D4RK RM7CE` 和 `D4RK RM7EG`，地图出现 `B43274N`。该节点可连通，服务器类型为 `D4RK/B1N`，SAI 显示 8 点防御，暂无有效访问。涉及的市场入口仍待验证。

`D4RK RM7MI` 也已连通。地图提供「登录」，这次 Deployment 界面未显示市场按钮。SAI 显示 `D4RK T4` 节点有 15 点防御，当前无有效访问。

在 `B43274N` 已连接时，在游戏地图搜索 `854.266.7.1` 并按 Enter，实测发现 `B43271N`。连接 `RM7-E1L2CT` 后可连到 `B43271N`，其 SAI 显示 27 点防御和暂无有效访问。`D4RK 2IV2` 实测也能连通，节点显示 22 点防御，地图未显示市场入口。

连接 `D4RK RM7EG` 和 `B43274N` 后，实测也可连到 `B43272N`。其 SAI 显示 36 点防御和暂无有效访问。

接取 `IP Cleanup` 前，核对市场和地图使用的节点名称。一次在地图搜索委托所写的 `D4RK T43272` 返回 `0/0`。可连通的 `B43272N` 仍需分别核对访问。另一笔委托的 `D4RK RM7CE` 可连通，SAI 显示类型 `D4RK T4`、防御 15 且暂无有效访问。

`D4RK RM7EG` 曾出现 Decrypt & Extract 委托。接单前打开游戏 SAI，实测该节点为 `D4RK T4`，防御 15。单装 `D-Badger v2.2` 并开机后，该节点仍显示没有可用工具和有效访问。接单前核对目标节点的实际访问卡及工具列表。

## D4RK via RM7-E1SCP

1. 在 `Home Market > Access` 核对 `RM7-E1SCP Transit` 已激活。在游戏地图确认 `RM7-E1L5` 和 `RM7-E1SCP` 已连通。此次实测时 `RM7-E1SCP` 刚结束维护。
2. 依次选中 `D4RK RM7CE`、`D4RK RM7MI`、`D4RK RM7EG` 和 `B43274N`。遇到「连接」就点击，等界面出现「断开连接」再去下一站。地图视野里看不到下一站时，可搜索节点名并用回车定位。同轮尝试连接 `RM7-S4L3` 时，游戏提示「无可用路径」。
3. 从 `B43274N` 连到 `B43273N`，打开游戏内 SAI 核对有效访问。本次目标防御为 12，暂无有效访问，`chat_fragments.txt` 仍待取得。
4. 查《私事》对话时，可以在 `D4RK RM7EG` 已连通后打开游戏 Browser 中的 4D4RK 书签。本次实测站点可加载，ChuckTheFerry 的最后一条对话仍为「成交」。

`D4RK RM7MI` 市场的「RM7EG 修复」详情说明，捐赠用于缩短节点恢复上线所需的时间。`B43273N` 的游戏访问需要在该节点的 SAI 单独核对。

后续一轮中转仍激活，三个 D4RK 中继已连通，`B43274N` 和 `B43273N` 仍提示「无可用路径」。准备配装前，先在当前游戏地图核对能否到达 `B43273N`。

## D-Badger loadout check

`Home Market > Software` 的 `D-Badger v2.2` 实测报价为 28,290 CR，要求 CRL 4.0，兼容 `D4RK/B1N`。点商品名可查看完整属性。详情标明需要专门的操作许可，工具在 302 的实际可用性待验证。

D-Badger 的 GPU 算力最低值为 0.72 PFLOPS，显存最低值为 0.83 TB。`OmniPix 23.2` 的总容量实测为 0.88 PFLOPS 和 1 TB 显存。`Loadout > 帮助` 说明并装时要计入其他程序的基础占用。按界面规格估算，若同装 `Cypher+ v1.4`，两款程序的 CPU 频率需求为 5 + 7.9 GHz，超过 `UNO 6.651` 的 12.7 GHz。购买前还要核对单独装机后能否达到 `B43273N` 所需的 12 点强度。

按最紧缺资源在最低值与最高值之间的比例估算，与这套配装上三款模块的实测值相符。D-Badger 的显存范围为 0.83 至 1.85 TB，现有 1 TB 估算约 11 点。`Loadout > GPU > Change` 可核对备件。本轮可用列表只有现装 GPU，D-Badger 的实际强度和操作许可仍待验证。

一次实测 `Force Recon 13D`（1.5 TB 显存）报价 30,935 CR，`Quartz 28-BR`（2.8 kW）报价 19,895 CR，与 `D-Badger v2.2` 合计 79,120 CR。可在同一市场核对这三项的实时价格和库存。

后续实测按同一报价购齐三项，商品提示可在配装找到。关机后先换 2.8 kW 电源，再换 GPU，卸下 Cypher、单装 D-Badger 并开机。`UNO 6.651`、`Force Recon 13D`、6 TB `Emerald H3S12`、`Quartz 28-BR` 的实际功耗为 2.4 / 2.8 kW，D-Badger 显示 23 点强度。买齐装机后可直接进入 `B43273N` 的正常工具挑战，实测通过并取得目标文件。同硬件单装 Porter-lite r4 的实测强度为 15。

## SOYUZ route

连接 `RM7-N2ECP` 和 `RM7-N2L2` 后，在游戏地图搜索 `855.529.4.17` 并按 Enter。连接找到的 `SRM7-N3L2`，再连接 `SRM7-N3L1`，地图会显示 `SRM7-M` 和 `SRM7-N4L2`。实测两者均能连通，SAI 分别显示 24 和 18 点防御。复查 `SRM7-M` 时，地图显示可登录且暂无有效访问，未显示市场按钮。

## 305 Herald's Trail

CORIE 3.104.9 更新公告将完成 `304 Line to the Ground` 列为解锁条件。完成 304 后重连 COR3，在 Quests 找 `305 Herald's Trail`。公告列出 304 和 305 的 CR 和名望奖励。[CORE Corp. 更新公告](https://x.com/cor3corp/status/2117553114806931812)

本攻略尚未实测 305 解锁和完成。推进后核对 Quests 和实际到账。Fragmentary Order 的账号折扣在官网结算页核对。

提前准备的 [303 无人机](drone.md)、[304 通信设备与投送](roadmap.md#304-line-to-the-ground-plan)、[305 QR 与档案站](roadmap.md#305-heralds-trail-plan)均已整理，社区路线仍待逐项在游戏验证。
