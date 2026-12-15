---
name: reference-thinknova-pipeline-flow
description: "触发:要动海报或视频 Agent 任何一环之前 → 先背这两条完整管线(海报4步/视频6步);本文是 07-08 快照,三处术语已过时,源真值见技术文档索引"
metadata:
  node_type: memory
  type: reference
  originSessionId: 7ae79179-08eb-4ee4-a0c1-aeeabe1f4300
  modified: 2026-07-23T16:57:59.993Z
---

> 2026-07-08 老板亲述并要求写死:"你和我对了 2 天流程,自己都不知道流程?" —— 动这两条管线任何一环之前,先把本条从头到尾走一遍,不许再把中间产物/子任务张冠李戴。

> 🔴 **2026-07-24 更正——本文是 07-08 快照,管线大形态仍对,但三处术语/机制已过时(源真值见 [[reference-thinknova-tech-docs-index]]):**
> 1. **编剧输出不是"lines+shots"**:技术文档《编剧输出与提示词拼装_07-09》定编剧输出 5 顶层字段 = `concept / firstFrameCell / boardCells(给板t2i,无台词) / cells(给i2v,逐子格8字段含台词) / lines(仅程序字数校验,不进prompt)`。**没有 `shots` 这个字段**,下文"shots 分镜"作废。
> 2. **编剧 systemPrompt 不是 PHP 写死**:07-09 起 `systemPrompt` 已是 config 可编辑键(代码只固化拼装结构不控内容);下文"systemPromptSource=builtin_default(PHP写死)"过时。
> 3. **台词不再"定长硬切"**:07-19 起用 `lineValidation`(masterPipeline.scriptwriter,按 copyLanguage 分语言口径)校验,下文"lines 被定长硬切/切在词中间"过时。

## 海报管线(offline_store_content,outputType=poster/image)
1. **商家填资料**(商品名/价格活动/店名/位置/卖点/比例/风格…)
2. **上传参考图**(人物/场景/产品,三类)
3. **文生文**:根据商家填的资料生成文案(text_generation)
4. **参考图 + 文生图 → 海报**:有参考图走 edits(图生图),无参考图走 generations(文生图)

## 视频管线(offline_store_video,outputType=video)——六步,一步都不能跳
1. **商家填资料**
2. **上传参考图 / 不上传**(人物/场景/产品,可选)
3. **文生文**:编剧生成台词+分镜(text_generation,deepseek;输出应为 lines 完整语义句 + shots 分镜)
4. **参考图 + 文生图 → 分镜图**:生成六宫格分镜板(storyboard);有参考图走 edits,无走 generations
5. **分镜图裁格 → 首帧**:按格位从分镜板裁出 t=0 首帧格
6. **首帧 + 分镜图 + 参考图 + 文生视频 → 视频**:i2v 请求 = image_url(首帧) + reference_image_urls([分镜图, 商家参考图…])

## 测试铁律
- **必须按完整六步在平台跑**,不许只查单个子任务就下结论(接口通≠功能通)。
- 子任务用 parentTaskNo 串成同一单再看,别把不同单的编剧/分镜/i2v 张冠李戴。
- 只在平台测,不用直连(客户用平台)→ 见 [[project-thinknova-offline-agents]] / [[reference-thinknova-config-powers]]。


## 🔴 09-15 老板当场纠正:旧线没有 TTS
旧线(`offline_store_video_agent`)的人声由**图生视频模型直接生成**,链路里根本没有 TTS 环节;**只有视频工作台(`offline_store_video_studio`)才有 TTS 层**(`studioWorkflow.ttsModelId`/`ttsVoice`/`ttsPacing`)。
⛔ 分析旧线成片的声音问题时不许提 TTS、不许拿 TTS 参数解释旧线的静音或断句。
