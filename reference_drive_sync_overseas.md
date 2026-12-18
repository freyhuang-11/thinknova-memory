---
name: reference-drive-sync-overseas
description: 给海外发布线交素材：12-19 起不再传 Drive，放本机 海外同步_上传区_1112 后告诉总指挥；下面的 Drive 做法只留作旧记录
metadata:
  type: reference
---
## 🔴 12-19 现行（老板在营销线亲口，原话见 [[feedback-boss-rulings]] 末尾）
- 「现在不需要给drive了,我们海外线在我们自己电脑里了」「你通知总指挥就好了」。
- 做法：海外用的成片（≤10MB 压缩件，英文文件名）放本机 `03_工作台/海外同步_上传区_1112/`，同名英文字幕放 `srt/`，然后给总指挥发一条：文件路径、时长、语言、有无 AI 标注、已查禁语。⛔ 再传 Drive，⛔ 自己直接找海外发布线派活。
- 「英文版」不是单独做的片：自家片是中文对白 + 画面里烧好的中英双语字幕，海外件 = 同一条片的压缩件改英文文件名 + 一份英文 .srt，不另外渲染、不花积分。
- 下面各节凡是「传 Drive」「写 vault 信箱」的步骤都停用。周一 Drive 清理：总指挥 12-19 定不做，定时任务已停（提示词留底在 `03_工作台/日报/定时任务留底_周一Drive清理_1219.md`）；Drive 上已有的文件都不动，删或移要老板亲口说。

- 文件夹：老板 Drive「ThinkNova_海外营销同步」（id 1yriA9njE8mEPGH7qJAL0kEOyv_bGEkfn），子文件夹「视频」（id 1VkE3MZBKdx8-h39ptx_qU7135kLPQ4MU）。顶层 00_更新说明_YYYY-MM-DD.md 写现行口径和本次新增。
- 文本或文档：Drive 插件 create_file（textContent，parentId 指文件夹）直接传。
- 视频：插件要 base64，太大不可行。改用老板 Chrome：先 ffmpeg 压到 <10MB（crf 25、maxrate 3500k）→ 打开文件夹页 → JS 注入一个 input[type=file] → file_upload 传进去 → 在 elementFromPoint(屏幕中下) 上依次 dispatch dragenter / dragover / drop（DataTransfer 带文件），Drive 就会上传。传完用插件 search_files（parentId）核对。（11-05 实测：tab hidden 也能上传成功，input 用 file_upload 塞、DataTransfer 在 elementFromPoint 上 dispatch 三个事件；单次 ≤10MB。）
- 每次同步后在 vault 信箱写一段提醒海外 Codex。
- 海外线主战场（老板 10-15）：FB、LinkedIn、X，可用 IG；每天信箱记一行数据，每周日写周分析。相关 [[feedback-boss-rulings]]
- 🔴 分工（10-18 总指挥确认）：海外线的需求只经总指挥派来、由总指挥审，⛔营销线直接接；成片传「视频」子文件夹后回总指挥一条：文件名、平台、时长、语言、有无 AI 标注、「已查禁语」（上传前逐秒查画面、字幕、口播，⛔ one line / single line / 一句话）。海外线的问题经总指挥转来。

## 10-18 片子流转
- 派活和审稿只走总指挥；营销线自己传 Drive「视频」并回执（文件名、平台、时长、语言、AI 标注、已查禁语）；Codex 从 Drive 取，问题经总指挥转。

## 10-18 海外营销线 Codex 不在本机
- 老板：海外营销线不在这台电脑上 ⇒ 给 Codex 的东西只能通过共享库（vault git）或 Drive，不能写本机路径。营销线自动发布脚本模板已放 vault 01-Projects/ThinkNova/参考脚本_营销线自动发布/。

## 🔴 每周一 Drive 清理（老板 10-21 定）
- 过不过时 ⛔ 营销线自己判，必须先问海外线：每周一在 vault 信箱「给海外营销」栏列出 Drive「ThinkNova_海外营销同步」（含「视频」）每个文件，请它逐条回「已发 / 已排 / 还要用 / 不再需要」。
- 只把它标「不再需要」的用 Drive 插件 update_file 改 parentId 移进同步文件夹下「99_归档」（没有就建）。⛔ trash、⛔ 删除；没回的一律不动，下周再问。
- 动完回总指挥 ≤5 行：移了哪些、还挂着哪些。
- **Why**：10-21 我凭版本号和禁语判过时，差点动海外线已排在用的素材（三张海报 IG 10-21、X 10-23 在用），老板纠正：要看对方发没发。
- 新素材照旧：上传前 ASR + 逐帧查禁语，同文件夹放 `00_说明_*.md`，信箱提醒 Codex，回执总指挥。

## 11-12 起常规（总指挥 16:1x）
- 每条新片英文版做完就顺手传 Drive「ThinkNova_海外营销同步/视频」（文件夹 id 1VkE3MZBKdx8-h39ptx_qU7135kLPQ4MU），不等通知；文件名 `ThinkNova_EN_<内容>_<秒>s_<MMDD>.mp4`，压 720p。
- 传法：Drive 连接器 create_file，base64Content 填 `sha256:<hex>:<绝对路径>` 文件引用（比 Chrome 拖放省事，16:10 实测通）；读回 fileSize 对本地字节数。
- 传完在 vault 信箱 `01-Projects/ThinkNova/信箱/海外营销_Codex.md` 写：文件名 / 时长 / 字节数 / 给哪类客户看 / 建议第一行文案，推 vault。
- 作废的不删，移到 Drive「ThinkNova_海外营销同步/99_归档」（id 1SiNFXWzbhHjZxDu-3kzSS1gqemBZKwAx）。
- 11-13 起（总指挥 12:3x）：每条英文版顺带传 SRT（同名 .srt）。用 faster-whisper medium 听成片出逐字稿 + 时间轴（不是 assemble 出的台词 srt）；专有词转写听错的按台词改回，并在信箱请海外线亲耳听。存 03_工作台/海外同步_上传区_1112/srt/。

## 12-14 老板定
- 海外发布由本机会话「海外发布线」（local_0ec6ae9e-c36f-40d3-b02e-61f44f801941）接手；排期前清单先报总指挥 → 老板。
- X、Facebook：自家片都排。LinkedIn：⛔ 贴店铺片；发和公司相关的图文观察、个人观点，以企业家（Frey）身份运营。
- 🔴 周一 Drive「逐条回文件状态」12-14 起只问本机「海外发布线」会话，直接发会话消息，不再写 vault 信箱、不再问 Codex（总指挥 12-14 10:5x 定，依据老板 12-13 把海外发布全交给它）。定时任务 f764c4d1 的提示词里第 ①③ 步还写着信箱，按这条做；12-22 前重建定时时把提示词一起改掉。归档仍是移动不删，说「还要用」的不动。
- 12-14 实测：Drive 连接器 update_file 只能移它自己 create_file 建的文件；从 Chrome 拖进去的会报「OAuth scopes do not allow moving this file」（search 结果里 canMoveItemWithinDrive 是 false 的就是这类）。这类要移只能在 Drive 网页里移（夜窗 02:00 后），移完用连接器 search parentId 回读核对。
- 12-15 实测：连接器移不动的文件可以在 Drive 网页移：打开 drive.google.com/file/d/<文件 ID>/view，对过文件名 → 点标题右边的「移动」小图标 → 双击 ThinkNova_海外营销同步 → 点「99_归档」那一行右边的「移动」（⛔ 点右下角的「移动」，那是移到当前这一层）→ 用连接器 get_file_metadata 回读上级目录。
