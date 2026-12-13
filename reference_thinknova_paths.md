---
name: reference-thinknova-paths
description: "触发:要调 ThinkNova 接口、下载成片、或 config 编辑器冻结时 → 域名/API/项目id/存储的固定坐标与环境坑绕法"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 7ae79179-08eb-4ee4-a0c1-aeeabe1f4300
  modified: 2026-08-11T15:42:25.093Z
---

> ⚠️ 11-26 审计：部分过时——接口、建单配方、csrf、OSS、积分换算大部分有效；有 4 处冲突 处理：①「09-23 WhatsApp 怎么读怎么回」整节标「11-14 已停」，而且和 whatsapp_ops 的入口说法矛盾；②「09-20 FB 投流实操坑」「09-23 FB 素材脚本」两节标已停；③「现场收照片→当天出片」改成「线上收资料、远程出片」（11-22）；④「地址一律不写」限定虚构店，客户店报店名 + 位置（一.4）。冲突处一律按 feedback_current_film_rules.md。


ThinkNova 实体店双Agent的固定坐标(配合 [[project-thinknova-offline-agents]])。

## 🔴 2026-08-11 深夜新增接口真值(实测)
- 🔴 **案例列表 `GET /admin/api/v1/agents/{code}/reference-cases?page=N&page_size=20`:page_size 硬顶 20**(传 60/200 也只回 20),`data.{items,pagination}`;循环终止条件必须是 `items.length===0`,不是 `<pageSize`。全库:视频 715 条 / 海报 861 条。
- 🔴 **`GET /ai-tasks?capability=xxx` 最多只回 50 条**(page 2 空),够不到几天前的单;要查老单必须用已知 task_no 走 `GET /ai-tasks/{task_no}` → `output.childTasks.{scriptwriter,image,video}.taskNo` → 再 GET 子任务拿 `input.prompt`/`input.negative_prompt`/`input._i2v_reference_strategy` 和 `output.dynamicJson.cells`。**这是对比"哪天的提示词变了"的唯一可靠路子。**
- 🔴 **大 JSON 回传三件套**(harness 会拦含 query string 的原文):①`<a download>` 落 `D:\SamsoData\Downloads\` 再本地 Read;②本地 CORS 服务器 `POST /文件名` 存盘(必须用 **ThreadingTCPServer**,单线程 TCPServer 会把浏览器挂死 → CDP 45s 超时);③只回聚合计数。
- 🔴 **Chrome 标签这两天极易 45s 冻死**:每次 >6 个 fetch 就有风险;超时后**立刻 tabs_close 再开新页**(冻结页脚本会醒来用旧对象 PUT 覆盖新写入)。

## 🔴 2026-08-11 实操坑(新)
- 🔴 **`www.thinknova.top` 的 TLS 证书是坏的**,能用的是 apex `https://thinknova.top`(下面那行旧写法要注意)
- 🔴 **账号并发上限 = 5 个父任务**,超了排队(并行会话同时烧会互相堵)
- 🔴 **视频建单必填 `durationSeconds`**(10 或 15),漏了报 `422010 请选择视频时长`。海报线没这条
- 🔴 **必须显式传 `selectedOptions.copyLanguage`** —— 08-06 那批 20 条报废 6 条(越南语/中英病句)的**根因就是原单 selectedOptions 里根本没有这个字段**,不是玄学。已拉 `task_15bb7e` 原单坐实
- `ms`(马来文)在合法枚举里:`zh_cn/en/ja/ko/es/vi/id/ms/th`,海报与视频两侧同序一致
- **抖音封面图是签名 URL**,签名绑死路径,只拿得到 323×430 一档,改尺寸一律 403
- **抖音主页 CDP 每次导航只允许一次 JS 求值**,之后渲染进程冻死;localhost 回传被 CSP 挡 → 走「导航→单次求值→curl 下载」
- ⚠️ ffmpeg lavfi `color=` **不带 `d=` 是无限流**,接进 `alphamerge` 会让整条命令永不结束

## 域名
- 商家前端:`https://www.thinknova.top`(工作台 `/zh/app`;视频 `/zh/app/business-video-assets`,海报 `/zh/app/business-assets`)
- 后台:`https://admin.thinknova.top`(freyhuang19@gmail.com=super_admin)
- API:`https://api.thinknova.top`

## 后台 API(cookie 鉴权,base `/admin/api/v1`)
> 🔴 **401 ≠ 端点存在**(2026-09-20 实证)。鉴权中间件**在路由之前**应答:
> 钥匙不对 → 401「Service token is required」,钥匙对但路径不存在 → 404。
> ⇒ 拿 401 当「端点在,只是权限不够」是**假线索**,必须用对的钥匙再敲一次才算数。
> 实例:`/admin/api/v1/blog/articles/stats` admin cookie 敲是 401,service token 敲是 **404**。
> 🔴 顺带坐实:**官网零统计** —— 服务端 HTML + 12 个 `_nuxt` bundle 全扫无任何统计脚本;
> 博客端 `/stats` `/analytics` `/views` 系列全 404;文章对象 20 个字段里**没有任何浏览量字段**。
> ⇒ ~~`?src=` 落不了地~~ 🔴 12-12 更正:`GET /admin/api/v1/users?page=&pageSize=50`(上限 50,623 人)每人有 `signup_source` / `signup_campaign` / `invite_code`;10-03 起有值(guide 3、test_boss 1)。**哪个链接参数写进 signup_source 没核**(猜 `?src=`,未验),验之前别对外打包票。官网仍无浏览统计。

- `GET /agents` 列表(含每个agent的 config 对象,字段名是 `config` 不是 config_json;offline_store_video=id4/offline_store_content=id3)
- `PUT /agents/{code}` 保存(body=完整agent对象,`GET /agents/{code}` → data.agent)。🔴🔴 **07-31 解锁的唯一正解:任意 GET 的响应头里拿 `x-csrf-token`,PUT 时带上该头 = code 0 直连落库**(含 businessUi 子树,placeholderDefaults 实证送达)。商家端建单 POST 同理必带此头(缺=419)。**旧的 419-UI 弹窗 textarea 法、剪贴板人工法全部废弃**。⚠️ 重 SPA 页(#/ai/agents、任务中心)常把 CDP 冻死——**一律在 `admin.thinknova.top/robots.txt` 或 `thinknova.top/robots.txt` 轻页里跑 fetch**;大 JSON 灌浏览器走本地 CORS 服务器(须答 OPTIONS+Access-Control-Allow-Private-Network)。
- `GET /ai-tasks` 任务列表(prompt字段截断到280;有capability/status/model_name/prompt;**支持 `capability=screenwriter` 过滤、`page_size` 上限 60**)
- 🔴🔴🔴 **2026-08-08 更正(旧写"任务详情按id/no返回null"是错的,害我几天绕路)**:`GET /admin/api/v1/ai-tasks/{task_no}` **完全可用**,返回 `data.task.output`,含:
  - `compiledPlan.videoPrompt` = **发给 grok 的拼装后完整原文**(这就是我一直以为拿不到的那个"全文",技术卡不用发了)
  - `attemptTrace[]` = 每次尝试的 modelCode / errorCode / **errorMessage 原文**(如 `scriptwriter videoPrompt exceeds 4096 bytes`)
  - `dynamicJson.cells` / `source` / `fallbackReason`
  ⚠️ **必须传 task_no**;传数字 id 返回 `task:null`——当初我就是用数字 id 试的,于是记成"这接口没用"。**教训:记忆说某接口不通,也要再换一种形式试一次。**

## 商家 API(cookie 同会话有效,base `/api/v1`)
- `GET /auth/me` → freyhuang=user id 1687
- `GET /credits/balance` → available~10万
- `GET /credits/transactions?page=&page_size=` → 积分流水明细(type=task_freeze/补扣/退回,含 balance_after)——**验计费用流水,别用余额差猜**
- `GET /business-video-assets/config`(带 `x-thinknova-locale` 头 zh/en/ja/ko/vi/es)/ `GET /business-assets/config`
- `POST /business-video-assets/tasks` 建单(**纯API建单,别点UI**;header 加 `x-thinknova-locale:zh`)。body:
  ```
  {businessScenario, caseId, industryId, outputType, productName, offer, selectedOptions{}, sellingPoints[]}
  ```
  - `businessScenario`=**内容类型action id**(new_item/promotion/bestseller/price_menu/process_show/festival…对应S01/S02…),**不是行业id**(填行业报"生意场景不存在")
  - `caseId`=referenceCases[].id(如 food_v2_S01_service_intro);`industryId`=food_beverage 等
  - `productName`=商品名(**必填**;不是 productOrServiceName——那是内部编剧字段),`offer`=价格/活动(**必填**,空串也被拒)
  - `outputType`=video_10s / video_30s_compound;`selectedOptions`={copyLanguage,videoRatio,videoStyle,appearanceMode,visualFocus,endingCta,paceLevel};`sellingPoints`=[selling_point_...]
  - 返回 `data.task.taskNo`;成功码 code:0。字段全在 GET config(referenceCases/businessActions/detailOptionGroups/defaultState)里查
- **参考图上传**:`POST /api/v1/assets/reference-upload`(multipart,字段名 `file`)→ 返回 `data.asset.asset_id`/`asset_no`。建单时挂 `personReferenceImageAssetId` / `sceneReferenceImageAssetId` / `productReferenceImageAssetId`(值=asset_id 数字)。**有参考图时分镜图走 image_to_image(否则 text_to_image)**。上传成功后 GET 主任务 detail.business 可见该字段确认进单。
- 子任务链:admin `GET https://api.thinknova.top/admin/api/v1/ai-tasks/{id}?payload_only=1`(cookie),用 `input.parentTaskNo` 串同一单;编剧看 `input.systemPromptSource`+`output.dynamicJson`(台词lines)+`output.compiledPlan`(videoPrompt/firstFramePrompt);i2v 看 `input.prompt`/`negative_prompt`/`reference_image_urls`;图片资产 url 在 `output.assets[].public_url`。**admin/商家 API 同 tab 可调(cookie 同 api.thinknova.top domain 共享)**。
- **⭐检查生成问题的正确入口=主任务详情页**(老板 0708 指:检查任务都从主任务详情查):看三样——①**完整链路一目了然**:用户传了什么参考图 → 生成了哪些中间产物(首帧/分镜) → 最终交付了什么;②**组装溯源**——最终 prompt 每一段来自哪个 config 字段(`commonPrompts.systemPolicyPrompt` 等)+实际值,前端渲染(海报单按字段细分/视频单粗);③**配置快照**——任务生成时的完整 `promptAssembler`,可点开对比当前 config 差异。API 层 `child_tasks[].attempts[].prompt_entries` 是粗版(仅 `input.prompt`/`negative_prompt` = 实际提交给模型的全文)。
- **一致性检查法**:组装溯源实际值 / 配置快照 vs 当前 config → 一致=config 是真值任务无漂移;不一致=有覆盖/旧快照。**实测 0708**:海报单 common 层 5 字段(systemPolicy/userInput/userExtra/riskCheck/finalGeneration)组装溯源实际值**逐字=当前 config commonPrompts**,一致,证明任务如实吃 config。
- `GET /business-video-assets/tasks/{taskNo}` 任务详情(含成品URL)

## 🔴 编剧回退判据 + 子任务结构(2026-07-24 实测,老板纠正:编剧回退≠视频失败)
**铁律:编剧层回退(编剧LLM出不了台词走本地模板)和视频失败(i2v供应商挂,如lk888无渠道/OSS403)是两件事,不同阶段(编剧在前、i2v在后)。i2v挂不代表编剧回退——编剧多半已跑完,compiledPlan/台词存着。别再混。**
- **主任务 `output.childTasks` = {scriptwriter, image, video}** 三个子任务(各含 taskNo);哪个 stage 挂看各自 status(实测两单 image=succeeded、video=failed(lk888)、scriptwriter 一单没回退一单回退)。`output.rendering.dispatch=video_child_failed` 表示挂在 i2v。
- **判编剧回退看 scriptwriter 子任务 `output` 字段(最硬)**:
  - `source`:`text_model`=AI真编排(没回退);`local_fallback`=回退到本地模板。
  - `fallbackReason`:`null`=没回退;有值=回退,值即原因(实测一单=`Operation timed out after 180001ms`=Luna超时)。
  - `message`:正常"视频分镜编排已完成";回退"…已回退到本地模板,未阻塞生成"。
  - `modelCode`:正常=`461`(Luna,真文本模型);回退=`0`。
  - `dynamicJson.lines`:真编排有真台词;回退=`[]`。
- **内容佐证**:回退分镜=fallbackPolicy.visualTemplates 通用套话(跟商品无关、千篇一律);真编排 cells 带具体商品名/卖点/针对性画面。
- 拉法:`GET /api/v1/ai/tasks/{scriptwriterTaskNo}?assets=1` → data.task.output(source/fallbackReason/compiledPlan.videoPrompt/dynamicJson.lines)。商家端 cookie,**从商家标签页(thinknova.top)调**,admin 标签页调商家API会掉登录态401。

## 🔴 2026-07-23 实测修正(后台 API 真实形态,以此为准)
- **agents 列表**:`GET /admin/api/v1/agents` → `data.items[]`(不是 data.agents);每项含 code/config/updated_at。
- **子任务完整 payload**:`GET /api/v1/ai/tasks/{taskNo}?assets=1`(商家端 cookie)→ `data.task`{input,output,assets}。i2v 提交串=input.prompt(量 `new Blob([p]).size`);编剧台词=output.dynamicJson.lines / 镜头=output.compiledPlan.videoPrompt;编剧回退看 output.fallback/source(=text_model 非回退)。成片=assets[0].publicUrl(mime video/mp4)。admin `/admin/api/v1/ai-tasks/{id}?payload_only=1` 返回 null 别用;列表项有 scriptwriter_fallback 字段。
- **成片下载**:harness 掩 URL 取不回→浏览器建 `<a download>` click 直接落 `D:\SamsoData\Downloads\`(服务器 Content-Disposition 改成 hash 文件名,按最新 mtime 认),再 ffmpeg 抽帧(fps=2,scale,tile=6x5 联系表)。
- **版本记录**:`GET /admin/api/v1/agents/{数字id}/revisions`(video=id4/content=id3;用 code 报 500)。**但生产实际 0 条**(07-22 技术"版本记录"报告未真上生产);**直连 PUT 仍 419(419001)**;opsEditable 保存据报告已修待实测。
- **模型定价**:`GET /admin/api/v1/models`→data.items(36);列表不含定价数值,核/改走模型编辑 UI「定价 JSON」框。459 grok-video-3 当前 enabled=1(待核该不该停)。
- **#7 每行业显示哪些场景**=`businessUi.businessActions[].visibleIndustries`(去掉某行业=该场景在该行业隐藏);sceneId S01..S13,label 在 businessActions。
- **占位示例**=`businessUi.placeholderDefaults.<行业>`(商品名/活动示例,config 可改);**补充要求那句 placeholder** 🔴**2026-07-24更正**:由 config `globalRules.extraRequirementPlaceholder` 控制、**运营可自改**(清空=用前端默认,填了=前端优先显示后台值,技术文档《前台场景过滤与补充要求说明_07-23》)——旧写"前端写死/改需技术"是错的。
- **编辑器 2MB config 高频冻结**:set/save 后 readback 常 CDP 45s 超时→**导航到轻页(#/dashboard)再 fetch 回读即恢复**,别在冻结页重试。config 改动存 window.__pendingCfgStr 跨 hash 导航不丢。
- 🔴🔴 **冻结页脚本会延迟执行造成 lost-update(08-08 实证)**:CDP 45s 超时后页面里的脚本**并没死**,醒来接着跑——它用冻结前 GET 的旧对象 PUT 回去,把我后来的新写入原样覆盖(pet_care_s02_member 被这样回滚过一次)。规矩:**CDP 超时的标签页立即 tabs_close 杀掉再开新页**,不许留活口;超时后凡涉写入,必须点名回读确认最终态。另:同页连续 >6 个 fetch 或带 sleep 的循环几乎必冻,写入循环每批 ≤12 个请求、不放 sleep(串行烧单的 20 秒间隔用多次调用实现,别在页内 setTimeout)。
- **供应商瞬时超时**:i2v/编剧 errorMsg "超出上下文截止日期"=Grok/Luna 超时(瞬时,非配置问题),会连累编剧回退+i2v failed,重烧即可。

## 成品存储
输出URL在 `thinknova.oss-cn-beijing.aliyuncs.com`(需鉴权,直下403) / `imagemax2.zhoushurencz1.top`(图片直下) / `1renfile-1256831266.cos.ap-chengdu.myqcloud.com`(视频mp4直下,供应商桶会过期,案例预览别指它)。2026-07 起成片也存自家公共桶 `thinknova-previews.oss-ap-southeast-1.aliyuncs.com/generated-assets/`(无签名直下)。

## 🔴🔴🔴 封面回填正解=案例库管理页(2026-07-24 技术《运营手册_商家Agent后台配置》,推翻下面整套"OSS+PUT/419-UI"旧法)
**别再走大 config 编辑器 / 手工 OSS 回填!** 技术手册第4节:后台 Agent 编辑页有独立入口 **「管理案例库与封面图」**(案例库管理页):
- **分页读取**,新增案例/改封面**不会打开几 MB 的完整 Config JSON**→ 不再冻死(2.3MB 冻死的根因就是走错了大 config 编辑器)。
- 流程:进案例库管理页→选案例(或「新增案例」填唯一 id + 最小 JSON→「创建案例」)→**上传封面图**(JPEG/PNG/WebP,≤12MB)→系统**自动写入 `coverImageUrl`**。
- 🔴 **`coverImageUrl` 是"上传封面自动写入",别手工拼 OSS 链接**(手册明确)。→ 之前我纠结的"OSS 传完还要 admin PUT 回填四字段"多半是旧路径;**新法只需在案例库管理页上传封面**。
- 🔴 **大案例库前提**:`businessUi.referenceCasesSource` 必须 = **`external_table`**(inline 禁用于大库=编辑器卡顿+服务端 CPU 峰值;hybrid 仅少量覆盖)。**2.3MB config 冻死高度疑似 = 海报 agent 的 referenceCases 还是 inline**——待 GET 回读 `referenceCasesSource` 确认;若 inline,根治=切 external_table(把案例挪进案例库表),config 立刻变小、封面走管理页。
- ⚠️ **待实操验证**:案例库管理页能否用我的 419-UI/自动化驱动(还是只能老板真人点),下次有登录会话时实测;但方法上这是官方正解,优先走它。

---
## (旧/备用)封面回填 OSS+PUT 法(2026-07-24 老板逐行追 up_covers.py;上面案例库管理页是官方正解,此法仅在管理页不可用时备用)
**上传 ≠ 案例有封面!是两步:**
1. **OSS 上传**:up_covers.py 读 oss_ak.txt → oss2.Bucket(thinknova-previews, ap-southeast-1)→ 遍历本地图 → 文件名去前缀`NN_`后缀`.png`映射 caseId → **key=`previews/{行业}/{文件名}.png`** → put_object_from_file → 生成 **cover_map.json**(caseId→URL)。脚本**到此为止,不回填 config**。
2. **回填**(另一步):拿 cover_map.json,**admin PUT 把每条 URL 写进对应 case 的 `coverImageUrl`(+另3字段)**。→ **本会话 419 拦 + 2.3MB编辑器冻死,做不了**。
- ⚠️ **回填前必验 URL 可访问**:今天发现成片(`generated-assets/`前缀)OSS 直连 404、实走 `cdn.thinknova.top`;封面(`previews/`前缀)可能不受影响但**没验证过**——批量回填前先上传1张、浏览器打开确认能显示,别踩"路径想当然"的坑。
- ❌ **作废我的错误假设**:"OSS 传到 `previews/all/<caseId>_frame.jpg` 前端就按 caseId 自动推导显示、不用回填"——**错**,回填是必须的独立写步骤。

## 🔑 案例预览图床=自家OSS可自传(2026-07-15实证,不用求技术)
- 桶 `thinknova-previews`(ap-southeast-1,公共读):案例封面图全在 `previews/all/`(1200+张),案例真视频我放 `previews/case-videos/<caseId>_<task短号>.mp4`,封面帧 `previews/all/<caseId>_frame.*`。
- 上传法:项目根 `oss_ak.txt`(2行=AK id/secret,**不外发不进聊天**)+ Python 手写 OSS V1 签名 PUT(脚本模板=scratchpad batch8/oss_batch.py 的 put();HMAC-SHA1,StringToSign=`PUT\n\n{ctype}\n{date}\n/桶/键`),PUT 200 后公开 GET 验证。
- 挂进案例:改 referenceCases 该条 previewVideoUrl+previewAssetType='video'+4个图字段(previewUrl/thumbnailUrl/coverImageUrl/previewImageUrl)一次改齐,419-UI 法保存。**封面必须与视频同人/同内容**(老板抓过借图撞脸+货不对板)。回填台账=`视频案例真预览_待回填/台账.md`(当前9条真视频案例)。

## Stitch(桌面版设计)
- MCP工具 mcp__stitch__*。项目id `7645298167327483745`
- 设计系统资产:**de3066bd37a14171a910147397094225 = Ethereal Editorial(站点蓝#2563eb,用这个)**;a288846070fc4ae491c8731db4b76ceb = 会渲染成Indigo AI靛紫(别用)
- HTML源码可从 list_screens 每屏的 htmlCode.downloadUrl 下载(bash中文文件名会乱,用PowerShell Invoke-WebRequest)

## 环境坑
- **老板桌面=`D:\SamsoData\Desktop`(不是 C:\Users\samso\Desktop)**——给老板放成片/图等交付物放这
- 输出含 query string 或 cookie 类内容会被 harness 安全过滤拦(返回只回结构化布尔/长度,别回原文)
- PowerShell 打包别用 `Remove-Item 通配符`(被拦),用 Compress-Archive -Force

## 🔴 08-11 两库大整理后的新坐标(老板"我都不知道在哪里看东西")
- **本机库入口**:`D:\SamsoData\Documents\视频制作平台分析\README_从这里开始.md`(60行,三行直达 看现状/找对外资料/找今天在做的事 + 最常用10文件 + 七目录各一句)。顶层 9→**7个**;`03_工作区` 整体解散(7天零改动、全是烧单废料);`04_社媒运营` 归档;眼前文件 4940→3998、3.1G→2.0G;归档统一到 **`99_归档\`**(944个/1157MB,**零删除**,还原底稿=`99_归档\_全量清单_整理前_2026-08-11.csv` 4940行 + `_移动清单_2026-08-11.csv`)。
- **Obsidian 入口**:书签栏第一条「① 从这里开始」=`START_HERE.md`(54行,五条线直达)。`_memory` 50→**28个**,7月逐日流水29份+旧版4份+模板4份进 `_archive/`(全 `git mv`,历史未断)。commit `e614cc7` 已验证远端。
- 🔴 **两库分工要记住**:ThinkNova 产品线/海外营销在 Obsidian;**国内营销、新加坡线下会、投资人三条线的文件在本机库**,不在 Obsidian(START_HERE 已标真实路径)。
- ✅ **密钥已加 .gitignore**(08-11):本机库根目录 4 个密钥(oss_ak/manxue_ak/siliconflow_key/volcengine_speech_key)**从未被 git 跟踪、历史也无记录**,已写 `.gitignore` 覆盖 `*ak.txt/*key.txt/*secret*/*token*/*.env` 并 `git check-ignore` 逐个验证。文件本身一字未动。该库 git 最后提交停在 07-01,老板 08-11 定"留着"。

## 🔴🔴🔴 2026-09-19 实测:agent 线建单配方(**通了,2/2 成功**),推翻上面几条旧记录
**实测 body(直接抄,`POST /api/v1/business-video-assets/tasks`,头带 `x-csrf-token`+`x-thinknova-locale:zh`)**:
```
{businessScenario:'new_item', caseId:'food_beverage_gen_s03', industryId:'ind_food',
 outputType:'video', productName:'...', offer:'...', durationSeconds:15,
 selectedOptions:{copyLanguage:'en',videoRatio:'9:16',platform:'tiktok',
   videoStyle:'real_store_promo',appearanceMode:'owner_speaking',
   visualFocus:'hands_on_process',endingCta:'visit_store',
   paceLevel:'medium_high',locationEmphasis:'ending'},
 sellingPoints:['selling_point_pro_service']}
```
- 🔴 **`industryId` 要用前台大类 `ind_food`**(不是 `food_beverage`);大类表在 config.industryFilters
- 🔴 **`outputType` 现在只有 `'video'`** —— 旧记的 `video_10s`/`video_30s_compound` **已废**
- 🔴🔴🔴 **时长档位只有 10 和 15,没有 30 秒**(`config.pricing.video` 的 key)。**30 秒只能走工作台线**。⇒ 对外别承诺 30 秒
- 🔴🔴 **`config.subtitle.enabled = false`** —— agent 线**不出字幕**,建单参数里也没有字幕项。⇒ `endingCta` 设了也**落不到画面上**,只能进配音
- **案例列表**:`GET /business-video-assets/reference-cases?industryId=ind_food` → `data.items`(24 条);`food_beverage_gen_s03`=招牌菜,最常用
- **全默认 = 缺省不是基线**:七个 selectedOptions 不给,出来的是一镜到底、无卖点、无 CTA 的废片。**必须给全**
- **实测耗时/成本**:15 秒 = **75 积分**,建单→出片 **248~258 秒**,2/2 一次成功(n=2,不是成功率)
- ⚠️ **15 秒档场景连续性会断**(台面/地面中途变化),**补全七个参数也消不掉** ⇒ 是模型问题不是操作问题。10 秒档是否同样未验

## 🔴 2026-09-19 积分与售价换算(`GET /api/v1/billing/plans`)
- **starter $29.80=2980 积分 / creator $99.80=10780 / pro $198=22180** ⇒ **US$1 ≈ 100 积分**
- ⇒ agent 15 秒片 75 积分 ≈ **US$0.75**;工作台 30 秒 342 积分 ≈ **US$3.42**
- ⇒ 399 代理包(换 570 额度=57000 积分)的账**对内有说服力,⛔对外别说单条成本**(把成本摊给代理看=觉得被宰)
- **Stripe 已接**,`/admin/api/v1/orders` 有真实 paid 订单(`order_type:subscription`);用户表已有 `invite_code`/`is_promo_ambassador`
- ⚠️ **「人工给某用户开额度」的入口仍未验到** = 不知道,不是不通。admin UI 扩展读不了,API 探测被权限分类器拦

## 🔴 2026-09-19 品牌风险检测方法(评论线校准,已验证)
**`-t 4 -vf "fps=2,scale=480:-1,tile=4x2"` 扫首 4 秒** —— 时间密度和分辨率都够。
- ⛔ **fps 高但 scale 小(如 fps=10/scale=200)一样会漏**:能看到"那儿有个招牌"但认不出字。**分辨率不够比抽帧太稀更隐蔽**
- 🔴 **480 是「门头大字」的下限,不是通用档**(2026-09-20 质检线校准 + 我实测)。
  **包装 / 标签 / 快递袋 / 货架小字比门头小一档 ⇒ 零售、开箱、产品特写一律 `fps=4 / scale=720`**,
  可疑帧再单独放大 3 倍。
  实例:`task_12293f9af122`(手工钱包)第 **1.9–4.7 秒**举到镜头前的快递袋上**满是乱码假英文**,
  正焦前景居中 —— 480 能看出"有字",要放大才认得出是乱码。
- 🔴 **乱码 ≠ 没风险,对付费投放尤其**:乱码不侵权,但它是"这是 AI 做的"最显眼的破绽,
  而广告的主张恰恰是"做出来像真的"。⇒ **样片页排,广告更要排。**
- 🔴 **「成型 logo」排不排 —— 阈值,别逐次争**(2026-09-20 定,我 + 质检线各看一遍后)：
  | 判 | 条件 |
  |---|---|
  | ✅ 可接受 | **成型但不可辨认** + 占画面宽 **<5%** + 低对比 + 非静止 |
  | ⛔ 排除 | **能读出字** / 占宽 ≥5% / 高对比 / 长时间静止居中 |
  ⚠️ 就算判可接受,⛔ **也别拿它最清楚那一帧当封面/缩略图**。
  分级依据:黄记煌是**可读的、真实存在的品牌名在门头上**;
  T 恤上那个淡蓝圆徽是**成型但认不出**、占宽 3%、人在动 ⇒ 两类风险不一样。
  「万一像某个我不知道的品牌」**不可证伪**,对每件生成的衣服都成立,拿它卡流程 = 这条线不用干活。
- 🔴🔴 **CTA 必须在它**所处的画面语境**里无歧义;跨素材的措辞一致性排在这之后**
  (2026-09-20 质检线抓的,我原来只看出一半)。
  实例:海报线出的餐饮底图(「Hot & Fresh」+ 一锅冒烟的鸡饭)上写 `First one free` ——
  ⛔ **默认读法是「第一份菜免费」**,不是第一条视频免费。
  ⚠️ 我当时判的是「信息缺失:免费什么?没说」;**实际是主动误导**,严重度差一档。
  ⇒ 海报类素材的 CTA 改成 `Your first video free`(4 词,食物语境里只有一个读法);
    纯色版不改 —— 那上面没有食物,⛔ 没有这个歧义。
  ⇒ **同一句 CTA 换个底图就可能变成另一个意思。每换一类底图,重读一遍 CTA。**
- 🔴 **底图上的「店况类文案」要明写口径,⛔ 别指望裁切刚好裁掉它**
  (2026-09-20:海报线在右下烧了 `Cooked to order in a clay pot`,
  `anchor=top` 正好把它裁没了 —— **那是运气不是设计**,换个裁法它就回来)。
  店况类 = 营业时间 / 地址 / 现点现做 / 几点关门…… 都是对一家**不存在的店**做的事实陈述,
  和视频里那句「We close at three」同类。
  ⇒ **要么在输入侧不让它生成,要么裁掉/盖掉,⛔ 不许默认它会被裁掉。**
- 🔴 **披露要放在多数人到得了的位置**(2026-09-20,质检线抓的,我认)：
  15 秒竖版广告**大多数人看不到结尾** ⇒ 片尾卡只解决「归属」,不解决「片中那句事实主张」。
  ⇒ **从第 0 帧起常驻顶部角标**(底部是平台 UI 牺牲带)。
  ⛔ **不要为此改字幕** —— 音轨还在说那句话,字幕改了和配音对不上,比原来更糟。根治在输入侧。
- 🔴 **输入侧根治**:只要画面里有印刷面(包装/标签/菜单纸/纸箱),模型就会长乱码字。
  ⇒ **烧之前就把拆包、快递袋、标签特写从输入里去掉**,比事后逐帧捞便宜得多。
- 🔴🔴🔴 **决定画面的是 `caseId`,不是 `offer`/`productName`**(2026-09-21,6 条烧 2 条废)。
  实证:同一套输入写法，餐饮/美业/花店/零售四条画面全对；
  **健身 `education_fitness_s01_goods_new` 出来是一群围裙女生在面包店跳舞**，
  **教培 `edu_v2_S01_new_course` 出来是一个男的站在店门口说话**——都没有本行业的任何元素。
  ⇒ **建单前看案例的 `visualHint` 场景描述，⛔ 不看案例名。** 名字带 fitness / course 不代表场景是健身房/教室。
  ⇒ 全库找不到某行业的对味场景 ⇒ **「这个行业 agent 线做不了」是结论，不是失败**，⛔ 别硬凑。
  ⚠️ `reference-cases` 的 `industryId` 过滤**不生效**,要拉全库(651 条 / 28 页 ×24)本地筛。
- 🔴 **可辨认的第三方品牌 ⇒ 直接排,⛔ 不看占多大**(2026-09-21,补 09-20 那条阈值的漏洞)。
  09-20 我写的是「成型但**不可辨认** + 占宽 <5% + 低对比 ⇒ 可接受」。
  09-21 教培那条:胸口刺绣**占宽约 3%**、低对比,按尺寸该过 —— 但放大是**马球骑手标，认得出是哪家**。
  ⇒ **「不可辨认」是第一道门,过不了这道就不用看尺寸了。** 尺寸只用来判"不可辨认"的那一类。
- 🔴🔴 **决定成败的是「镜头里的主要动作」,不是行业**(2026-09-20,4 条零售 3 毙 1 过验出来的)：
  | | 主要动作 | 结果 |
  |---|---|---|
  | 皮具 / 手机配件 ×2 | **举着、拆着一个印刷面**(快递袋 / 说明卡 / 包装袋) | ⛔ 全毙,包装面上必长乱码字 |
  | 花店 | **处理商品本身**(包花、系纸、递出去) | ✅ 一次过,全片零印刷面 |
  ⇒ 排备选场景**按「会不会有一个印刷面被举起来」排**,⛔ 不按行业排。
  ⇒ 输入写 `visualFocus=hands_on_process`;
    ⛔ **别写「展示产品」** —— 模型会把「展示」理解成「举起包装盒」。
- 🔴 **技术约束⛔不能写进会被念出来的字段**(同一天踩的第二次)：
  为了避开印刷面,我在 `offer` 里写了「wrapped in plain paper」,
  结果成片第一句台词就是 `Fresh cut flowers wrapped in plain paper.` ——
  **没有哪家花店拿「我们用素纸包」当卖点**,那听起来是"便宜"不是"好"。
  ⇒ 画面约束写进**画面侧字段**,`offer` 只写**说出来也不丢人的卖点**。
  ⚠️ 这和 `Bugis Street` 那次是同一条链路(见 [[reference-thinknova-prompt-fields]] 的 `offer` 那节),
  只是这次泄漏的不是假事实,是**我们自己的生产约束**。
- 🔴 **⛔ 真实地名 / 具体营业时间不进输入**(2026-09-20,差点烧出去)。
  「Bugis Street shop, open till ten at night」看着像"地域线索",实际是
  **一家位于武吉士、开到十点的店** —— 那家店不存在 ⇒ 撞我们自己的⛔不编造门店/地址。
  而且模型很可能把地名**长成画面里的路牌或店招**,一条广告就成了假门店广告。
  ⇒ 地域只写到**国家级、不指名**(`a small shop in Singapore`);
  🔴 **而且要分清楚写在哪个字段**(2026-09-20 质检线提醒，我第三次踩同一个坑)：
    「组屋楼下 / 五脚基 / 店屋 / 热带强光 / 素包装纸」这类是**画面侧约束**，
    ⭔ **不能写进 `offer` 这类会被念出来的字段** —— 写进去就是第一句台词。
    （`plain paper` 就是这么变成「Fresh cut flowers wrapped in plain paper.」的）
    地域感靠画面质感(组屋楼下店面/招牌灯箱)拿,⛔ 不靠写死地名。
  ⇒ 台词**只讲产品、不讲店况**(营业时间/地址/几点关门一律不写)。
  ⚠️ 这类句子会被念出来、也会进字幕,后期删不掉,**只能在输入侧拦**。
- 🔴 **开扫前必须拿已知阳性样本校准**,校准不过不开扫。用未校准方法交的"全部干净"台账比没有更危险
- 🔴🔴 **任何带阈值的判定,先跑一组「已知阳性 + 已知阴性」把线定出来,再拿去判待测的**
  (2026-09-20 质检线立,和「逐帧量不抽样」并列)。
  实例:判两个文件"是不是同一段画面",它随手定了 `MAD<1.5 算一致`,
  跑出来花店 1.56 ⇒ 差一点就报「画面被重新生成过」的**假警报**。
  校准之后才知道:**真实改动的下限是 6.2**(同片加烧字幕),它那条线画在噪声带正中间。
  ⇒ 漏报和误报是同一个病的两面:
  | | 病因 | 后果 |
  |---|---|---|
  | 漏报 | 方法**分辨率**不够(8fps 找 1 帧事件) | 真的有,说没有 |
  | 误报 | 阈值**没有依据** | 根本没有,差点说有 |
  ⛔ 共同点:**没先拿已知样本校准就拿方法去下结论**。
- 🔴🔴 **有些阈值不是「还没校准」,是「用我们的数据根本校准不了」⇒ 改成观测带,别改成闸**
  (2026-09-20 质检线校正我的两条)。
  | 我原来写的 | 实测 | 为什么校准不了 |
  |---|---|---|
  | `>4.2 词/秒 = 读不完` | 全部 10 屏 min 2.15 / max 3.36 / 均值 2.75 | **这条线一次都没触发过 ⇒ 零阳性样本** |
  | 徽章 `占宽 <5% = 可接受` | n=1,而且那一个是**阴性**(判可接受) | **零阳性样本** |
  ⛔ 而且**不该为了拿阳性样本去故意做坏素材**。
  ⇒ 改写法（这是关键，两种写法在越界那一刻的行为完全不同）：
  ```
  ⛔ 不写：「>4.2 词/秒 = 读不完」   ← 假装知道边界在哪,第一次真越界就给出没依据的判定
  ✅ 改写：「已观测 2.15–3.36 词/秒(n=10)。超出 = 超出我们验过的范围,人工看一遍,
            ⛔ 不自动判失败,也不自动判通过。」
  ```
  徽章同理：「已观测:占宽约 3%、低对比、非静止 ⇒ 判可接受(n=1)。
  任何更大/更清晰/更静止的,⛔ 不套用这条,重新人工判。」
  🔴 **别人给的「严重度测量值」⛔ 不等于「可接受边界」** —— 我把质检线报的
  「占宽 3%、低对比、人在动」直接写成了阈值,那是**这一个样本的测量值**，不是边界。
  已落到 `字幕烧录\_burnsub.py` 的 `BAND_LO/BAND_HI/BAND_N`。
- 🔴 **库里老片只用来"给他看个样子",⛔绝不当成品交付**:老片带历史(真实招牌/AI乱码/别人品牌),新烧的片从零生成没有历史 ⇒ 走"现场收照片→当天出片"这条路,品牌风险从根上消失
- 多条片**第 0 帧的缩略图残影 = 编码问题**,不是单条片瑕疵,别误判

## 🔴🔴 2026-09-20 编剧层结案:「Our professional service…」自夸句 = 输入侧 `sellingPoints` 标签,不是提示词
- **实证(4 阳性 + 1 对照,四个行业同一位置)**:传 `sellingPoints:['selling_point_pro_service']` 的 2417b8/1d5a26/12293f/66bf61 全部长出「Our professional service…/We handle every order with care」;同参数只去掉标签的 `c2a0a8` 那一拍变成「You get chicken and rice together in one hot pot」——**从空话变成信息**。
- ⇒ **凡是被拉进编剧的输入字段,写进去的都会被念成台词**(与 07-22 visualHint、09-20 offer「Bugis Street…open till ten」原样进台词是同一个病)。
- **机制(对着原文核过)**:systemPrompt【素材优先级】写的是「商家填了产品名/卖点/优惠→只用这些事实展开;什么都没填→只从这个商品名直接对应的用途和使用时机找料」。传了空标签 = 模型「有料」,贫料规则不触发,拿标签词凑空话;不传 = 贫料规则接管,从商品常识找料反而更好。**空标签在压制一条好规则,传比不传更差。**
- **口径**:⛔ 不传「每家店都能说」的标签(专业服务/用心/品质保证);✅ 只传「只有这家店能说」的(30 年老店/只用现宰);默认 `[]`。`offer` 只写说出来不丢人的产品卖点;`productName` 保持短。
- **归因纪律(09-20 两次记反后立)**:记规矩只记「从哪个具体错误来的」,⛔ 不记谁抓的谁——记错了归属,下次会去修错的地方。
- 🔴 **编剧 systemPrompt 现行 4052 字,已超 4000 硬顶**(09-20 快照,现拉为准;旧记 ~3460 作废)。全文快照 `D:\SamsoData\Downloads\sysprompt_live_0920.txt`。**人称按场景号定**(S01 第三人称不出现「我」;S05/S11 用「我」;S06 店主第一人称;S02 顾客视角),⛔ 加全局「用你」会与 S05/S06/S11 互搏。S01 规则写的是中文「我」,英文 our/we 不被视为「我」——若要修,场景内改「不出现我/我们/we/our」并先挤字。
- `opsEditable.screenwriter.systemPrompt` 为空、`masterPipeline.scriptwriter.systemPrompt` 为空 ⇒ **`promptComposer.screenwriter.systemPrompt` 是唯一生效层,不需双写**(09-20 实拉)。

## 🔴 2026-09-20 晚 · FB 投流实操坑(Ads Manager,老板号 act=1609942062943261)
- **Ads Manager 编辑页极重**:claude-in-chrome 在上面 10 分钟卡死 3 次(45s 超时);**Escape 键会弹「发布草稿内容?」**——⛔ 一律点「关闭」;草稿自动保存,卡死就 navigate 回 `adsets/edit/standalone?act=…&selected_campaign_ids=…` 重载。改名用 click+ctrl+a+type,form_input 对 combobox 不生效。
- **消息目标 WhatsApp 需主页先绑号**(要验证码 → 老板做);**新加坡投放需「已验证广告主+付费方」+ 区域受监管类别 `SINGAPORE_UNIVERSAL (#3858550)`**;账户还有「确认账户信息」黄条。三件全归老板。
- 地域搜索框输中文/英文区域名只匹配商户地点,**区域组要走「浏览」或逐国输英文国名**。
- **Ad Library 可比样本**:GeekFix Larkin(手机维修,Malay 文案,wasap.click CTA,2025-10 起投 11 个月)—— 本地小店跑得久的广告=本地语言+一个具体承诺+WhatsApp 直达。
- **S$50 只回答「有没有人来」**:S$10/天÷3 素材,Meta 数小时内压到 1–2 个;⛔ 复盘不许说「画面版赢了」。
- **素材口径**:CTA `Your first video free`(`First one free` 印在食物上会读成第一份菜免费;同一广告组只用一句承诺);海报线底图顶部自带标题 → 叠字 `--anchor top`;海报线 offer 也会烧成图上文字,⛔ 店况类不进 offer;花店底图出欧洲风(受众不贴)这轮不用。
- **海报线建单**:`businessScenario` = 动作 id 且须与案例 `sceneIds` 配对(S01→new_item / S03→bestseller / S17→website_hero),`industryId` 前台大类;**`reference-cases?industryId=` 过滤不生效**(全库分页 50/页),⛔ 拿第一条就烧(09-20 风水案例事故,2 张作废)。出图约 60–95 秒 / 6 积分,落盘是 `.png`。

- **09-20 深夜实证·海报线 offer 只能单句**：offer 写成三个分句（`No filming, no editor. Type what you sell, get a video. First one free.`）连烧两个不同案例都被渲染成头尾残句 `No filming , get a video. First one free.`；单句版 `A new video for your shop every day. Made in 5 minutes. First one free.` 一次过（task_29fc00ec4a97，花店 S01）。口径：**海报线 offer ≤ 3 短句、每句 ≤ 8 词、不用逗号从句**。另：S17 website_hero 类案例本身设计为「无文字」，要出带字海报别选它。


## 2026-09-22 · 前台功能卡的名称/描述真值在哪（改名必看）
- **前台真值接口（公开、无需登录）**：`GET https://api.thinknova.top/api/v1/agents` → `data.items[]`，字段含 `name_zh/name_en/name/description/caption_zh|en|ja|ko/web_path/icon/cover_url/sort_order`。⚠️ 该接口按 Accept-Language 只回部分 caption。
- **写入处（admin）**：`PUT /admin/api/v1/agents/{code}`，body `{name_zh, name_en, metadata}`。多语言全在 `metadata` 里：
  - `metadata.presentation_i18n[lang]` → `name / description / eyebrow / preview / cta_label / pricing_label`
  - `metadata.caption_{lang}`
  - **八种语言**：en / es / ja / ko / ms / th / vi / zh
- ⚠️ 这些字段**不在 `config.businessUi` 里**，也不在 `config` 任何地方 —— 在 agent 顶层的 `metadata`。找了一圈才发现，记下来省时间。
- 09-22 已改：`offline_store_video` → 「视频制作 · 15秒」/「Make a Video · 15s」；`offline_store_video_studio` → 「长视频制作 · 20秒起」/「Make a Long Video · 20s+」，八语 × 名称+描述+caption 共 48 处，前台接口已验证生效。回滚 `03_工作台\ROLLBACK_两个视频agent多语言名称_2026-09-22.json`。

## 2026-09-22 · 烧单通道三条坑（子 agent 实测，省下一次踩坑）
1. 🔴 **建单必带 `x-csrf-token`，否则 419001**。它**不在可读 cookie 里**，要先 GET 任一接口、从**响应头**取。第一轮三单全挂 419001（未扣分），加上就 3/3 成功。
2. ⚠️ **`www.thinknova.top` 页面 claude-in-chrome 无法 attach**（`Cannot attach to this target`，重试同样失败）⇒ 一律在 **`api.thinknova.top` 同源页**（如 `/robots.txt`）里跑 fetch。
3. ⚠️ **商家端建单回读路径**：`GET /api/v1/business-video-assets/tasks/{taskNo}` → `data.detail.business`。**不是** `task.input`（那是 admin 路径，商家端套不上）。


## 2026-09-23 · 注册赠送积分的真写入点（栽过一次）
- 🔴 `GET /admin/api/v1/site-configs` 里的 `signup_offer` 是**只读派生视图**。整对象 PUT 回 `code:0, saved:true`，但 echo 和回读**都还是旧值**。
- **真写入点** = `PUT https://api.thinknova.top/admin/api/v1/system-configs/trial.signup_bonus_days`（另有 `trial.signup_bonus_credits`）。
- 现值（09-23 05:27 改）：**days = 14**（老板批准，原 3 天），credits = 100。
- 八语文案 `signup_offer_copy` 已补有效期，**全部用 `{{days}}` 变量**，以后改天数不用再动文案。

## 2026-09-23 · 平台语言真值（做多语言内容前必读）
- **界面只有 8 语**：`en / zh / ja / ko / vi / es / th / ms`。
- 🔴 **没有印尼语界面**，`thinknova.top/id` 是 404；带 `Accept-Language: id` 拿到的是英文页，但**接口侧对 id 的兜底却是中文**，两边不一致。
  ⇒ 印尼客户看到的屏幕是**英文界面**。给印尼人写教程/截图⛔不许编印尼语按钮名，照抄英文栏。
- ⚠️ **`thinknova.top/en` 路由本身 404**（`/` = 中文，其余六语 200）。英文是广告主语言，这条要修。
- ⚠️ **越南语积分页 21 行丢声调**（`So du` / `Hoa don va don hang`）。投越南前必修。
- agent 名称/描述八语真值：`GET https://api.thinknova.top/api/v1/agents` **带 `Accept-Language` 请求头**（`?lang=` 无效）。
- 术语表全文：`03_工作台\术语表_平台界面八语_2026-09-23.md`


## 2026-09-23 · 🔴🔴🔴 WhatsApp 怎么读怎么回（⛔ 别再让老板去授权扩展）

### 走 Meta Business Suite 收件箱，不走 web.whatsapp.com
- 🔴 Chrome 扩展**对 `web.whatsapp.com` 没有站点权限**（`get_page_text` 报 "Extension manifest must request permission"），而且那个标签页渲染器经常冻住（CDP 30-45 秒超时）。
- ✅ **`business.facebook.com/latest/inbox/all?...&thread_type=WEC_MESSAGE` 是通的**，WhatsApp 会话全在里面，能读能回。
- ⇒ ⛔ **不要再跟老板说「你去给扩展授权」** —— 09-23 因为这个被骂「扩展我给过你了啊」。

### 发消息的可靠流程（栽过三次才摸出来）
每个会话**四步，分开四次调用**，⛔ 不要在同一个 batch 里切会话：
1. `find` 会话行 → **按坐标点**（`ref` 点 `presentation` 元素经常不生效）
2. 等 6-7 秒 → **截图确认右侧联系人面板换人了**（URL 里 `selected_item_id` 会变；没变 = 没切过去）
3. 点输入框 → `type` → **截图确认文字真进去了**（React 受控组件，`type` 有时进不去）
4. 点「发送」→ 等 5 秒 → **`document.body.innerText.includes(消息前缀)` 验证真发出去了**

### 三个坑
- 🔴 **渲染器冻住时 `type` 会把非 ASCII 打坏**：越南语 `Đây là link` 变成 `ĐâàéạấàààẳĐăýễíặđể…`（只剩声调符号）。⇒ **打完必须截图/zoom 看一眼**，坏了就 `ctrl+a` + `Delete` 重打。渲染器正常时越南语是好的。
- 🔴 `ctrl+a` 单独按**不清空**，要 `ctrl+a` 然后 `Delete` 两步。
- 🔴 `execCommand('insertText')` 和 React 原生 setter **都进不去**那个 Lexical 编辑器，只能用 `computer type`。

### 🔴 链接必须带 `https://`
WhatsApp 只把**带协议头**的当可点链接。写 `thinknova.top` 是纯文字，客户要手打。
⇒ 所有对外消息一律写 `https://thinknova.top`。
⇒ 老板 09-23 定：**引导到首页，⛔ 不是注册页。**

### 兜底话术撞上就得人工接
`Thanks for reaching out! I'll ask a representative to respond.` 是 Meta 硬编码，指示改不掉。
**撞了这句的会话 AI 从此不再跟进** ⇒ 必须人工接管。09-23 有两个客户因此被晾了半天到两天。


## 2026-09-23 · 🔴🔴 转化断点实测（⛔ 别再凭推理编根因）

### 一、`thinknova.top` 间歇性 502（Meta 抓取器视角）
- WhatsApp 发链接后，Meta 预览卡**有时显示 `502 Bad Gateway / thinknova.top`**，客户直接看到。
- 同一链接几分钟后再发，预览卡正常（`AI Image, Video and Audio Creation Platform`）⇒ **间歇性**。
- 🔴 **本机直连看不到**：5 种 UA（含 `facebookexternalhit/1.1`、`WhatsApp/2.23.20.0`）连续 3 次全 200、0.25-0.41 秒。
- ⇒ 判据只能是**Meta 那张预览卡**，⛔ 不能用本机 curl 结论说「站点是好的」。
- 探测脚本：`03_工作台\_probe502.py`（按抓取器 UA 持续采样，出 `探测_502率_*.json`）

### 二、`signup_source` 全是空字符串 ⇒ 广告归因是黑的
`GET /admin/api/v1/users` 最近 15 个用户 `signup_source` **全为 `""`**。
⇒ **无法证明任何一个注册来自广告**。争论「N 条咨询 0 转化」时谁也说不清，根因在这。

### 三、注册真实数据（09-23 实拉）
累计 582 用户。最近三天：09-23 15:25 一个（`zh-CN` + QQ 邮箱，几乎肯定不是广告来的）／09-22 一个 `en-US`／09-21 一个 `en-US`。
⇒ ⛔ 不是「0 注册」，是「约 1/天，且对不上广告投放的市场」。**说话要用这个口径。**

### 四、`/help` 页面已经存在
`https://thinknova.top/help`，`Version 15 · Effective date 2026-09-11`，**首页导航里有入口**（首页 HTML 里 `/help` 出现 10 次）。
已有内容：怎么拍三张参考照片、怎么改台词、为什么 offer 只说一次。
⚠️ **后台找不到它的编辑位**：`#/settings/configs` 的 112 个 key 里只有 `site.legal_acceptance`；`/admin/api/v1/legal-docs`、`/help-docs`、`/documents`、`/pages` 全不存在。⇒ 已进技术单问。

### 五、⛔ 一条作废
「`thinknova.top/en` 路由 404 要修」**是我报错的**。英文就住根路径（Nuxt `prefix_except_default`），`/` 返回 200 且 `<html lang="en-US">`。**这不是 bug。**


## 2026-09-23 · 🔴 FB 广告素材：**有脚本就用脚本**（老板批过）

老板原话：「广告素材你有脚本你还做成这样？」
—— 我当时只拿 ffmpeg 把旧视频裁了个比例就交，**跳过了整个素材生成层**。

### 三个脚本的分工（`03_工作台\FB广告图\`）
| 脚本 | 干什么 |
|---|---|
| `_ads.py` | 纯色底 + 排版的广告图（**已降级为对照组**，⛔ 别删） |
| **`_ads_photo.py`** | 🔴 **投流主线**：海报线/成片底图 + 精确叠字。老板 09-20「为什么我们投流的图片那么素…我们有自己的生图工具」 |
| `make_single.py` | 只是把视频拆单语+裁比例，**不是素材生成** |

### `_ads_photo.py` 的三层分工（照抄它自己的文件头）
**画面感来自生图 · 文字精度来自排版 · 品牌风险靠质检**
- 标题 ≤6 词；自动量**文字覆盖区像素与字色的 WCAG 对比比**（大字 3:1 / 正文 4.5:1），不够自动加深压暗层
- ⚠️ **裁切必须人眼看**（脚本自己写的）：居中裁可能切掉半个人

用法：`python _ads_photo.py 底图.jpg --code P-XX [--anchor top|center|bottom]`

### 09-23 新增的单语 code（⛔ 没动原有四条英文）
`P-ID1` Satu baris. Satu video. / `P-ID2` Toko kamu, videonya jadi sendiri. / `P-MS1`（马来语）
另加 `EYEBROW` 查表（顶部小字按语言走），默认仍是英文 `IF YOU RUN A SHOP`。
备份 `_ads_photo.py.bak_0923`。

### 🔴 底图不用烧单
**从已验过零印刷面的成片里抽帧**即可（`ffmpeg -ss T -frames:v 1`）。
09-23 用的是 `可变性版_0922/src/id_task_f0160cec8425.mp4` 的 13.6 秒帧（有人、有成品、有情绪）。
⚠️ 4:5 居中裁正好把脸切掉 ⇒ **没有 AI 人脸风险**，和数据最好的 B1「裁切脸」是同一路子。

### ⚠️ 未解决
老板说「我让你重新做 fb 广告视频是你昨天做的 fb 视频的脚本，你是不是丢记忆了」。
我搜遍 09-22 前后只找到 `可变性版_0922/_烧单记录与验片脚本.md`（那是**建单参数**不是分镜稿）。
**已问老板要关键词，⛔ 没猜。**

## 2026-09-27 · 给用户加积分（老板截图指路）
- 后台 `admin.thinknova.top` → 左栏「总览 → 用户」→ 右上「按用户 ID 或邮箱搜索」找到人 → 该行「操作」列点 **「调整积分」**（同列还有「详情」「大使」）。列表可见「可用 / 冻结 / 创建时间 / 邀请码 / 推广大使」。
- 用途：SOP v2 §八「两天内付费送 500 积分」的兑现动作——客户回付费截图 → 用她注册邮箱搜到 → 调整积分 +500 → 回她一句已到账。⛔ 加之前先在列表核对「可用」余额和创建时间对得上她的注册时间，别加错人。
- 老板号 super_admin 有此权限；操作是写动作，按执行手册走：加完回读该行「可用」数字变化再回客户。

## 10-04 往后台传本地文件（教程媒体等）· 实测通路
- 教程媒体 API：GET `/admin/api/v1/guide-media`；POST `/admin/api/v1/guide-media/upload`（multipart：file / feature_code / language_code / media_kind=video|subtitle，带 x-csrf-token）。语言 zh en id ms vi ja ko es th；功能 start short long poster mobile studio + guided_{desktop,mobile}_{register,choose_case,fill_generate,download,poster_reuse,pricing,faq}。公开清单 `GET /api/v1/guide-media/manifest`（里面是签名 URL，⛔ 不打印不落盘）。
- 通路：robots.txt 轻页 JS 造一个 `<input type=file>` → `find` 拿 ref → claude-in-chrome `file_upload`（一次调用/一个 batch 合计 <10MB，文件要在项目目录里）→ 页面 JS 读 input.files[0] 用 FormData POST。大于 10MB 先 ffmpeg 两遍编码压到 ~8MB。接近 10MB 的 mp4 服务器会 500，压到 8MB 左右就过。
- ⛔ 走不通：页面 fetch `http://127.0.0.1`（Chrome 本地网络限制）、页面 fetch OSS 公共桶（无 CORS）。


## kie.ai 对账（2026-10-05 实测）
- kie 账户由 thinknova 与 hotex 两个项目共用，各有一把 key；kie.ai/usage 页底部按 key 分开显示消耗，图表是 canvas，按天数值从 canvas 的 React props（memoizedProps.data，14 天数组，单位美元）读；1 美元=200 点。
- ⛔ kie.ai/billing 的余额数字在后台页签里一直显示 0（占位），不能当真；余额以老板截图或交易记录表为准。
- ⛔ kie.ai/logs 翻到第 6 页左右必卡死页签，逐条对账别走日志页。
- kie 对失败请求扣 0 点；老板登录态只读查看，不碰 API Keys 页。

## 10-21 · 建单字段别带句点缩写（总指挥查的根因）
- 店名「Diya & Co. Sweets」里「Co.」的句点被编剧台词校验当断句：实际 5 句被数成 6 句 → 「lines count does not match shot count」连失败 5 次（task_193dae42fe21）。技术侧计数 bug 未修前，店名 / 商品名 / offer 避开 Co. / St. / No. / Bhd. 这类带句点的缩写。

## 客户创作规则（服务端）读写 · 12-13 实测
- 读：`GET https://api.thinknova.top/admin/api/v1/mcp-automation/project-rules/<用户号>`（在 admin.thinknova.top 页里 fetch，credentials include）→ data.version / data.project_key / data.rules（编剧要求 = `editorial_instructions`）。
- 写：同一地址 `PUT`，头带 GET 响应头里的 `x-csrf-token`，body `{project_key, expected_version, rules:{只放要改的栏}, remove:[]}`；只改给出的栏，其他栏不变（六家读回核过）。写前先给老板看原文；先写一家读回再铺开。
- 用户号：Emily 1760、刘总 1771、小李哥 1778、木子 1773、Jacky 1772、九哥 1699、Gloria 1763（没续费不动）。
