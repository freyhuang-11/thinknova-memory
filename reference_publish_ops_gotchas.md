---
name: reference-publish-ops-gotchas
description: 营销线发布/回读/渲染的坑（10-05~10 实测）：队列绝对路径、每周任务一错整批停、TikTok 商业标网页删不掉、列表虚拟滚动、抖音列表滚不到、内存与夜间渲染窗口
metadata:
  node_type: memory
  type: reference
  originSessionId: 6862e621-cd1a-482c-a813-ec6d018d14ad
  modified: 2026-10-10T04:27:33.103Z
---

脚本都在 `03_工作台\发布队列\`、`TikTok\_auto\`、`周复盘_1007\`、`新内容_M系列_1008\_build\`。

**发布队列**
- `_auto_publish.py --queue` 必须给**绝对路径**：它会切到平台目录再调 publish.py，相对路径会 FileNotFoundError，0 秒就失败。
- 子进程用 `sys.executable`，⛔ 裸 `python`（Windows 下会解析到没装 playwright 的那个解释器）。
- 每周任务 `ThinkNova_PublishQueue` 只在**周日 22:00** 跑。批里任何一条失败，整批就停，后面全不上平台（10-04 卡在一条 TikTok，10-11~18 的 24 条差点漏）。⇒ 周日前后都要核：`已批准\` 里 10 天内的 job 是否已移到 `已上线\`。
- 超过 10 天的会「留到下次」。抖音在内存很低时可能 2400s 超时、无日志：先去后台核确实没发出，再重跑；可以把小红书拆到单独队列先跑。

**TikTok**
- 带「商业内容」声明（brand:true）的定时帖，**网页版删不掉、改不了**（Delete 是灰的），只能老板在 App 里操作 ⇒ 上平台前文案一定要定稿。菜单里照样有 Delete（`_del_sched_tt.py` 的 dry 会显示 ok），点了也不报错，但帖子不会删。回读必须先在搜索框里搜文案，虚拟列表里没看到不等于删掉了（10-11 A3 就这么误报过一次）。
- Studio 作品列表按发布时间倒序、虚拟滚动。`_probe_sched_row.py` 找不到靠后的行；要边滚边读 inner_text（每次 wheel 600，最多约 30 次）。
- 单条留存：`周复盘_1007\_tt_an.py <item_id...>`，2 秒留存在 `_原始数据\tt_an\net_*.json` 的 `video_retention_rate_realtime` 里取 timestamp=2000；item_id 从 `pull.py tt` 的 net json 里拿（schedule_time 是 UTC 秒，+8 小时）。
  - 🔴 `_tt_an.py` 每跑一次 net 文件都从 000 重新编号（会覆盖），`net_index.txt` 却只追加 ⇒ 跨次读会串号（10-10 把 0.30 误读成 0.16–0.18，差点误杀一个角度）。**一次只跑一个 id，跑前把 net_* 挪走，跑完马上读**。24h 播放直接看 `an_<id>.txt` 里 `Video views` 下一行。
- 改简介会弹拼图验证码 ⇒ 交老板在 App 里改。用发片档案搜索也会触发验证码，⛔ 用它做搜索。

**抖音 / 小红书**
- 抖音作品管理列表超过约 36 条以后，`_probe_dump.py` 的鼠标滚轮滚不到老的行，要换成拉内层容器的 scrollTop，或者抓列表接口。
- 小红书回读用 `发布队列/_resched_xhs_probe.py "<标题>"`（它会滚内层 div.content），稳定可用。
- 🔴 视频号封面一直「生成中」、发表灰：页面要下 rhino_video.wasm（4.8MB），这台机器 63 KB/s，页面自己下会中止。publish.py 已先预取进缓存（11-05 探测 + dry 各过一次，样本少）。内存低于约 0.3GB 时页面卡死，别硬试；任务列表和发布页列在 shadow 里，locator 要用主页面。位置只能搜附近，选「不显示位置」。设可见权限：视频号 _set_private.py、抖音 _dy_set_private.py。
- TikTok 图文走上传页 Photos 标签（默认 Videos，input 只收单个视频）；publish.py 的 job 写 files，11-05 只 --dry 过。
- `_tt_list_ids.py` 自己拿 _render.lock，⛔ 再包 `_with_lock.py`，否则死锁一直占锁（11-05 空等 1 小时）。
- Git Bash 里 `_with_lock.py . cmd /c npx ...` 的 /c 会被改写，0 秒退出还报退出码 0；要写 `cmd //c`，渲完看文件在不在。
- 🔴 小红书标题上限 20 按页面计数算，一面国旗算 4 字：超限时点发布无反应、不报错。publish.py 读 `.max_suffix` 拦截（11-04）；计数以页面为准，⛔ 自己数。
- 定时换新版：`发布队列\_swap_sub_1007.py Lx` 流程是删旧 → 回读剩 0 → 排新；删不干净就停，避免一条变两条。删定时属于删平台内容，要老板亲口同意。

**渲染 / 内存**
- 本机总内存 7.8GB，白天空闲常常只有 0.1–0.4GB。HyperFrames 渲染要空闲 ≥0.8GB，否则会截图失败（Page.captureScreenshot）。后台等待 2 小时会被系统停掉。
- 总指挥批的夜间窗口：**每天 02:00–08:00 M 系列优先渲**，一次一路；01:00–02:00 只做轻活（老板 10-24 22:3x：占电脑的重活 02:00 后做；原「01:00–05:00」11-01 作废）。白天只做轻活：ffmpeg 剪切、写 spec、调 API。
- `_render.lock` 有残留时，先看 token 是谁的、那个进程还在不在，再只删自己 / 已经死掉的那一个。
- ⛔ 同时挂两条都在等锁的后台任务：锁一释放，两边同一秒抢锁，双双报 `RACE on lock` 退出，还留下一个拼坏的锁文件（10-10 实测）。要排多件重活，就写成**一条**顺序链。

**平台出片**
- 平台标「成功」，交付件也可能是坏的（解码报错，或只有 48 字节）。这时去同一子任务下找能解码的原片，并报技术。

- 🔴 **小红书封面 = 视频第 0 帧**（publish.py 不设封面）。L 系列午间档第 0 帧是黑底 / 还没出字，发出去封面一片黑（10-12 老板截图指出「招牌墙」那条）。规矩：**建小红书 job 前先抽第 0 帧看一眼**，必须有画面和标题；不行就让成片第 0 帧带标题，或者给 publish.py 加上传封面这一步。看已发 / 已排的封面：`发布队列/_xhs_covers.py [N]` → `_xhs_covers.jpg`（只读）。
- **TikTok 自定义封面（10-13 dry 通过）**：job 写 `"cover": 本地 jpg/png`，publish.py 会 Edit cover → Upload cover（文件框 accept=image/jpeg,png）→ Save。**主页九宫格只显示封面中间 3:4**（弹窗里写着 Preview in profile (4:3)）⇒ 标题放画面中间那块。
- **统一封面模板（总指挥 10-13 定）**：`新内容_知识片_1012/mk_cover_916.py 视频 秒 第一行 第二行 输出.jpg`（9:16，标题在中间 3:4 区，白 / 黄两行，⛔ 标点 / 品牌标 / 网站）。**第二行黄字 = 钩子句：观众痛点或反常识断言**（例「店里一个人都没有」），⛔ 产品 / 功能词。从下一批新排的 TT 起用，抖音 / 小红书先各 dry 一条。


## 11-01 双重锁卡死
- `_auto_publish.py` 自己会等 `_render.lock`（最多 1 小时）；⛔ 再用 `_tools/_with_lock.py` 包它——包装器拿着锁，脚本等锁，互相卡死（11-01 02:06 卡 12 分钟，进程里没有浏览器子进程就是这个症状）。直接跑 `_auto_publish.py`。
- 本机 `python` 现在先命中 D:\hermes\hermes-agent\venv\Scripts\python.exe（再转 pythoncore-3.11），不影响运行，查进程时别误判成别的程序。

## 11-01 视频号
- 网页登录态约 14 小时就掉（10-31 22:06 扫、11-01 12:17 已失效）。排前先跑 03_工作台/视频号发布/_list_probe.py 看 logged_in；老板不在电脑前就跑 _qr_login.py，把 _qr/qr_latest.png 裁出二维码放大发聊天，老板手机扫（12:45 成功）。
- 点「发表」后会弹「以下事项需注意…真人出镜需验证 / 我知道了」，不点掉不提交；publish.py（开发区）已补：点「我知道了」→ 还在发表页就再点一次「发表」。中止后先 _list_probe.py 核「将于…发表」再重跑。
- 小红书 job 正文字段叫 body，且要列表（一段一项）；写成字符串会被当成逐字分段。

## 11-01 工具包换 GitHub 仓库
- 技术 11-01 下午把工具包换成独立仓库 thinknova-mcp（00c501b）：YouTube 发布 `--dry` 只做本地检查，真上传必须加 `--execute`（旧的不带参数直接传已停）。营销线现在用的是本地 v2 开发区脚本，不受影响；换新版时注意。
- 技术提醒：客户材料⛔ 写「所有平台都实测过」（总指挥在问老板）。

## 🔴 11-03 视频号两个坑
- 定时：脚本日历点选后「定时读回 19:00」，实际存进去是 **00:00**（11-08 教程那条）→ 读回要以作品列表里「将于…发表」为准；修好前不排视频号。
- 视频号作品列表在子框架（iframe）里：page.evaluate 只找主框架会 0 匹配；删除要先悬停那一行再点它自己的「删除」、只在弹出的对话框里点确认、等列表真加载完再读回（空白页读回 0 会误报「已删」）。
- N3_猫老板_平台版_A视频原声.mp4 上传两次都卡死（发表按钮一直灰），同编码别的片 1.5 分钟传完 → 换片。

## 11-03 小红书网页版看参考内容
- 网页版（xiaohongshu.com / rednote.com）弹「登录即可查看 / 登录后查看搜索结果」扫码框时，**点右上角 × 关掉弹窗就能看内容**（老板 11-03 亲口教）；⛔ 为了看参考去扫码、⛔ 填手机号。看完把标签关掉。

## 🔴 11-02 共用 Chrome：点网页的活交总指挥
- 本机所有会话共用一个 Chrome 主窗口，前台标签只有一个（通常是总指挥的 WhatsApp）。我的标签永远是后台：hidden、outerWidth=0、JS / zoom 超时、标签号自己变——⛔ 当成窗口最小化或内存不够，也 ⛔ 让老板点开窗口。
- Search Console 收录、Drive 上传、后台录入：把网址 + 步骤发给总指挥（SendMessage），它用前台标签做；我用 Drive search_files 等只读方式复核。详 03_工作台/_通用做法_Chrome窗口与上传.md 第二·五节。
- 下面 11-01 那段办法在「只有我一个会话用 Chrome」时才管用。

## 11-01 Search Console（Chrome 窗口最小化时也能做）
- 标签 hidden / outerWidth=0、JS 超时时：关掉旧标签 → tabs_context createIfEmpty 开新标签 → navigate → 用 claude-in-chrome computer 的 zoom（截局部）能把页面「叫醒」；之后 find 拿输入框 ref → left_click ref → type 网址 → Return 照常生效（hidden 也行）。computer screenshot 会报 clip.scale 错，用 zoom 代替。
- 每页：JS 点掉「关闭」→ 等 2 秒 → click ref → type → Return → JS 等 14 秒判「网址尚未收录」再点叶子节点「请求编入索引」→ JS 分段等（单次 JS ≤40 秒，否则 45 秒 CDP 超时）→ 认 dialog 里「已请求编入索引」。JS 返回值⛔ 带 location（带 query 会被拦）。
- 一天约 10 页。

## 🔴 11-08 视频号定时（根因已找到）
- 先点日期、再点时分 → 输入框显示 19:00，表单组件里提交的 time 仍是默认值（N6 被存成 17:00）。正确顺序：开日历 → 翻月 → 先点时、分 → 最后点日期（点日期才提交）。
- 核对只认表单组件：输入框往上找 `__vue__.$data` 里有 isChecked 的那个，`time` 是毫秒时间戳（publish.py 的 form_time()）。发表后仍以列表「将于…发表」为准。
- 11-08 15:17 回读截图里出现过「删除定时视频」确认框（没点确定），原因未查——回读阶段有误点删除的风险，查清前每次真排后人工看一眼列表。

- 🔴 11-10：新内容_知识片_1012/_dl_task.py 按 OSS 取「最大文件」= 没后处理的原片（响度 -64～-9 乱跳）；**视频成品一律用 get_result 的 download_url 下交付版**（-14 LUFS）。图片可以照旧用 _dl_task。

## 拼片脚本用哪份（11-10 总指挥定）
- 自 11-10 起拼接片统一用 `03_工作台/客户工具包补丁_1110/render/assemble.py + captions.py`（总指挥合并版，键表 `客户工具包补丁_1110/说明.md`）；1105 那份停改。
- 和 1105 版的差异：片尾卡默认字号 110（要原样写 `end_card.size: 96`）；镜头比用的时长短报 SHOT_TOO_SHORT、不定格末帧；每镜 srt 按镜头 start 平移、超出丢弃；sub_box 必须关（白字黑描边，⛔ 底框）；双语用 subs2（第二语言小一号浅黄）。
- 新片第一条拼完抽帧对样式，有差异发总指挥，⛔ 自己改脚本。
- 要换画面不换声音（如盖掉某几秒）：先用 ffmpeg 做一份「画面拼接 + 原声」的新素材（例 新片_拼接_1110/视频/交付/R2fix.mp4），再当普通镜头进 job，不动脚本。

## 小红书读回：接口状态码不能当「已发布」（11-11 实测）
- `_xhs_note_links.py` 打印的「状态=1 / 时间=」来自笔记列表接口：视频笔记定时中也可能是 状态 1、时间=创建时间（例「店关门了，宣传还在跑」接口 11-08 16:04 / 1，卡片实为「定时发布 2026-11-14 20:00」）。
- 判断发没发以卡片原文为准：`_resched_xhs_probe.py "<标题片段>"`（只读，打印卡片「定时发布 …」或发布时间 + 观看数，存截图）。图文笔记发出后接口时间会变成实际发布时间、观看数会涨，可作旁证。

## 11-13 起 · 排定时前必跑文案自查（老板 11-13 00:0x「后面新排的改」）
- `python -X utf8 03_工作台/发布队列/_copy_check.py <任务.json …>`，退出码 1 = 不过，不排。查：免责句、正文四句（末句动作按片子定，⛔ 一律去评论区）、非小红书要出现 ThinkNova、小红书 ⛔ 价格/品牌名/主页/私信/联系方式、全平台 ⛔「主页」。
- 标题是否在描述片子要人看（遮住视频只看标题，四类老板停不停）；第 3 句价格等数字现拉核过才写。
- 只管新排的；已排、已公开的不动。YouTube upload.py、视频号 publish.py 在工具包发布版里 ⛔ 改，所以自查是单独一步。标准原文：vault 营销视频知识库「发布文案」19.1–19.4；样例 新片_1112/文案_新标准_1112.md。
- 🔴 视频号（11-13）：登录约十几小时～几天失效，没有开放接口。每次老板扫完码，趁有效把往后一周以上排满（视频号最远能排 12 天，11-13 实测排 11-25 通过；定时登录失效后照发）。保活试验：每 4 小时只读跑一次 03_工作台/视频号发布/_list_rows.py，记失效时间。TikTok：开了 Your brand 的帖网页删不掉、只能手机 App；定时最远 10 天。
- TikTok 读评论 / 私信（11-13 实测）：Studio 评论页 tiktokstudio/comment 能直接读；商家后台 business-suite/messages 私信列表在内嵌框里（innerText 要遍历 pg.frames），先关「Level up」推广框（点右上 ×，Esc 无效）；点进旧帖评论会弹**拖滑块验证** → ⛔ 碰，停；点消息请求会弹「Use Contact Card · Accept」条款框 → ⛔ 点。要看全只能请老板手机看。脚本 TikTok/_auto/_acq_read.py --comments --requests。
- TikTok publish.py 会把任务的 tags 字段再拼到 caption 末尾 → caption 里 ⛔ 再写 # 标签，否则重复（11-14 宠物店 / 头疗 / 蜡烛 / 手工皂 / 保险代理 5 条踩了）；_copy_check 已拦。
- 出片：同一件货（狗绳、耳环这类）四镜都用同一张货的参考图出首帧，否则颜色配比镜镜不同（11-16 狗绳被总指挥点）；片尾按人群写（实体店写行业「给 X 店」、副业「给小生意」、自有品牌「给小品牌」、中介「给房产中介」）。

## Instagram（12-04 起归营销线，@frey_lifedate，老板 Chrome 已登录）
- 网页版**有定时**：发帖最后一步「添加 AI 标签」下面就是「定时发布内容」开关（日期下拉 + 时 / 分两个输入框，至少 20 分钟后）。工具包 instagram/publish.py 文档写「网页版没有定时」是过时的（老板 12-04 指出），⛔ 再照它说。
- 老板 12-04 定：IG 所有片子都定时发。做法 = Chrome 里 instagram.com/scheduled_content →「定时发布内容」→ read_page 找对话框里 type=file 的 ref → file_upload（单次 ≤10MB，成片先压 1800k 码率）→ 裁剪选 9:16 → 继续×2 → 填配文 → 开 AI 标签 → 日期 / 时间（时分框用 JS focus `input[aria-label=Hours/Minutes]` 再打字）→ JS 回读配文和两个 checkbox → 点「预设发布时间」→ 刷新日历翻到那一周核到才算排上。 🔴 核 IG 排期只看这个 IG 定时日历：网页排的 IG 定时在 Meta Business Suite 日程本里看不到（12-19 总指挥在日程本找不到片 17 的 IG，到这里才核到）。
- 「预设发布时间」是对外动作：要老板在营销线亲口同意（12-04 已说「所有片子都做定时发」）。

- 🔴 12-06 踩坑：组里旧 IG 标签 JS 一直超时 45 秒，我连续 6 小时报「窗口最小化，等老板还原」——实际老板没最小化，是**标签自己卡死**，而且 11-02 这条早就写了 ⛔ 当成最小化、⛔ 让老板点开。**JS 超时第 1 次就照 11-01 办法：关掉卡死的标签 → 在组里新开一个 → navigate 重试（新开组内标签不算开新窗口）；还超时就把报错原文报总指挥**，⛔ 等老板。
- 截图坐标：screenshot 回的图宽 = 视口宽（1536），按图上像素点就行；⛔ 再乘 2。
- 🔴 12-06 起 IG（及 Facebook）文案单独写，⛔ 直接照搬 TikTok：Meta 把「Comment 👇 / drop your guess below / 评论区见 / 点赞转发」算互动诱饵、降分发（总指挥审 91 附件，transparency.meta.com Engagement Bait）；只留「点名一类人 + 具体问题」。_copy_check ⑦ 已加（IG 任务按 ai_label 字段或 _ig_ 路径识别）。12-06 前已排的 IG 02–10 都含这类句子，按「已排不动」没改。
- 🔴 12-11 02:0x IG 上传卡在处理条的原因（实测·一次）：Chrome 前台标签是老板的 Gmail，我的标签 visibilityState=hidden；后台标签里用同一个本地 mp4 建 <video>，12 秒 readyState 仍是 0（片长都读不到），IG 要先读片子才进裁剪页，所以一直停着。截图、zoom、组内换新标签都没用（新标签也开在后台）。看前台是哪个标签：PowerShell `Get-Process chrome | ? MainWindowTitle`。**先看标签 visible 再传，hidden 就别传**；没做过「标签可见时同一条能传」的对照，⛔ 说成已证实。读 IG 数字、点 Search Console、看 YouTube Studio 在 hidden 标签里都行。

## Search Console 请求重抓（12-11 实测，hidden 标签里 7 页都成功）
- 每页一轮：navigate 总览页 → 等 15 秒 → 点 (760,33) → **zoom 截一小块（不截这一下，字打不进去）** → JS 对 `input[role=combobox][aria-label*="任何网址"]` focus + select → type → Return → 等 28 秒 → JS 核页面上的网址等于要查的那个，再点「请求编入索引」→ 等 50 秒 → 核「已将网址添加到优先抓取队列」。等 35 秒不够；没核到回执就重点一次。
- ⛔ 和发布脚本同时跑：物理内存掉到 0.2 GB 时截图超时，TikTok 上传页也 30 秒打不开（12-11 02:44 一米拉茶因此中断）。

## rednote 定时上限 = 14 天，精确到钟点（12-11 实测）
- 12-11 02:34 排 12-26 20:00 → 脚本中止「定时没落上」，线上没留下；要等 12-12 20:00 以后才排得进。排期先算：定时时刻 − 14 天 = 最早能排的时刻。
- 🔴 12-12 02:0x 实测：内存紧时 Chrome 会把组里的后台标签丢掉，标签 ID 变掉，`innerWidth` 变成 0（IG 网格空白、zoom 报「viewport 0x0」）。办法 = 组里先新开一个标签，再关旧的，窗口就回到 1536 宽（两次都好）。每次接着用之前先 tabs_context 拿新 ID。
- Search Console 请求重抓：点完等 50 秒不一定够（4 页里 2 页没等到），等 70 秒再核；没核到回执前 ⛔ 跳下一页。
- rednote 读评论原文：`发布队列/_xhs_comments_read3.py "<标题片段>"` 能用（点封面进详情）；_read2 走的评论管理页已经没有了。笔记列表五个数 = 浏览 / 评论 / 其余三个还没核。
- IG 单条成效：帖子页点「查看成效分析」→ /insights/media/<id>/，有观看人数、收藏、分享、进主页、新关注（hidden 标签里也能读）。
- 回小红书评论：用 发布队列/_xhs_reply_comment.py "<标题片段>" "<昵称>" "<原文>" --dry 先看截图（_xhs_reply_dry.png），再去掉 --dry；12-12 第一次用，发出后页面上看到「作者」回复。
- 🔴 12-13 02:0x IG 标签进不了前台，这些都试过没用，⛔ 再试：页面里 window.open（被拦，返回 false）、页面里插一个 target=_blank 链接再点（不开新标签）、组里换新标签（仍在后台）。看谁在前台：PowerShell 只截屏幕最上面 120 像素看标签栏（scratchpad 的 shot.ps1 写法：CopyFromScreen 0,0 → 1536x120）。窗口最小化时 innerWidth=0，用 ShowWindowAsync(句柄,9) 能还原，但还原后前台仍是别的标签。hidden 标签里 IG 主页 Reels 网格也可能不渲染（12-13 读到 0 条）。（「唯一办法 = 老板白天点」12-14 起作废，见下一条。）
- 🔴🔴 **12-14 03:4x 对照做完，IG 排定时的固定做法（不用找老板）**：同一条片（一眉），标签 hidden 时传完停在处理条 30 多秒；把 Chrome 窗口提到屏幕最前后 visibilityState=visible，8 秒进裁剪页，6 条连着排完。hidden 有两种来源：① 我的标签不是 Chrome 里选中的那个；② 选中了但 Chrome 窗口被别的窗口（比如 Claude 应用）整个盖住。做法：tabs_context 拿当前标签号（会变）→ PowerShell 对 chrome 主窗口句柄 SetForegroundWindow（先 keybd_event 按一下 Alt 再调，才提得上来）→ 读 visibilityState，visible 才传；② 能自己解决，① 仍要人点一下标签（用脚本给 Chrome 发按键 / 点标签 ⛔）。老板在用电脑时 ⛔ 抢屏幕。传的文件看任务里的 file 字段（不都在 Instagram发布/）；一条约 2 分钟：传 → 裁剪选 9:16 → 继续 ×2 → 配文 → AI 标签 → 往下滚 → 日期点日历 → 时分 → JS 回读 → 预设发布时间 → 等「你的 Reels 已预设发布时间」→ 翻日历核。find 工具现在会报 403，用 read_page。
- 🔴 **12-18 补：hidden 的第三种来源 = IG 标签在另一个 Chrome 窗口、而且最小化了**。`Get-Process chrome` 的 MainWindowHandle 只给一个窗口（当时给的是老板的 ThinkNova 窗口），提它没用。做法：EnumWindows 列出全部窗口 → 找标题含「Instagram」且以「Google Chrome」结尾的 → IsIconic 就 ShowWindowAsync(h,9) → 按一下 Alt → SetForegroundWindow → visibilityState=visible。
- **IG 单条成效页可以直接开**：instagram.com/insights/media/<数字编号>/，编号 = 短码按 A–Z a–z 0–9 - _ 的 64 进制换算。有播放、观看人数、赞、分享、收藏、进主页、新关注；**没有观看时长和划走比例**（只有手机 app 有）。帖子页「查看成效分析」旁边的「速推」是花钱投放，⛔ 点。
- TikTok「最多提前 10 天」精确到钟点：12-13 02:12 排 12-23 19:00 被脚本拦。排期先算：定时时刻 − 10 天 = 最早能排的时刻（19:00 的片要等 10 天前的 19:00 之后）。
- rednote publish.py --dry 填完不退出（留浏览器给人看），外面要套 timeout；超时杀掉时日志会写「Page crashed」，那是被杀，不是出错，线上不留东西。正式跑完若「列表里没读到定时时间」，用 _night_read.py 看卡片行「定时发布 / 日期」核。
- _gsc_inspect.py 60 页要跑 7 分钟左右，输出重定向时加 python -u，timeout 给 900。
- 写稿（12-13 晚）：自查表 = 03_工作台/对标_AI剧情片_1205/写稿连贯性检查_自家.md（已照 current_film_rules「类型片标准」重排，第六节是作废对照表）。类型片 = 画面上拍出来的荒诞，写实小品算正经片；⛔「卖点只说一次 / 全片一个悬念 / 人物不报店名 / 每条私信 / 荒诞只说不拍」。段长：出片只有 6–10 秒和 15 秒两档，带人脸参考图按 10 秒（总指挥实测，营销线没核过）。
- **IG 排定时打配文前先查光标**（12-16）：别的会话的 TikTok 空跑盖住了老板的 Chrome，页面变 hidden、截图尺寸从 1118 变 1398、坐标全偏，配文没进输入框，字母触发了 IG 快捷键（弹出通知和快捷键面板）。做法：点配文框后用 JS 查 `visibilityState` 是 visible 且 `activeElement.isContentEditable`，不满足就 throw 让整批停下；提交前的日期 / 配文 / 开关核对照旧（这次就是它拦住的）。开工前先看 _render.lock 和有没有「Chrome for Testing」在跑。
