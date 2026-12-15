---
name: reference-hyperframes-production
description: "触发:要做 HyperFrames 口播正片/纯动效成片之前 → 完整工作流+关键坑(视频嵌进带 data-start 的 div 会冻成静帧)+文件位置"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 6862e621-cd1a-482c-a813-ec6d018d14ad
---

> 只用于纯动效片、旁白长片、教程片；剧情片不走这里。 出片、台词、对外说法一律以 [[feedback-current-film-rules]] 为准。

**ThinkNova营销视频生产线(2026-07-16建成,已产出5条成片)**:老板录口播/生成素材 → 我用 HyperFrames(npm,配小蓝prompt bank方法论)全自动合成交付。

## 🔴 关键坑(都踩过)
- **8GB内存机器渲不动"75s全程透明人像"**:alpha源强制提取成PNG序列,Chrome解码位图累积~3GB后固定帧号卡死(878帧),换采帧模式/清缓存均无效。**解法=三层合成(07-18定型,正片①②实证)**:①底版comp(去掉person+slam,轻量jpg输入)正常渲;②砸字层单独comp渲透明webm(--format webm);③ffmpeg叠人像+白描边(alpha膨胀dilation×6≈CSS白描边)+叠砸字层。脚本=_合成源文件/gen_layers.py(自动拆层)+run_queue2.sh(全流水线含composite滤镜图)。
- **data-media-start+data-duration不得超过源片时长**:提帧在源片末尾截断,渲染到缺帧时刻就60s无进展被看门狗杀掉(报"capture stalled"),留≥0.5s余量。
- **视频嵌进带data-start的div会被冻结成静帧**——视频必须顶层直挂+自带id+样式圆角边框(border-radius/border直接写在video上)。
- 非1080×1920的视频当全屏背景会摆不满→先ffmpeg预缩放到1080×1920再喂。
- 中文字体必须 `@font-face src:local('Microsoft YaHei')` 否则报错掉字;emoji可用。
- 每个常驻层独立data-track-index(同轨重叠报错);根目录只能有一个含composition-id的html(多了会重复发声)。
- 渲染≈时长的8-15倍(75s片约10分钟);check的对比度/遮挡报错可用data-layout-allow-*标注豁免。
- 抠像质量取决于录制背景干净度;杂背景会保留门框/柱子残块。
- transcribe需装whisper-cpp(没装),用scratchpad/asr-venv的faster-whisper代替;PYTHONIOENCODING=utf-8必须。

## 素材库(对外推介/营销视频_导演台/成品素材库)
01海报7张(行业_内容_task短号命名)/ 02视频成品=15s AI口播成片(奶茶小吃餐饮美甲服装家政KTV+甜品/女装新增;美睫理疗花店已投单生成)/ 03界面录屏(抖音用素材.mp4=32s全流程)/ 04操作长片3版 / 05视频截帧8张。台账=_命名与用法.md。

## 10-19 更新（老板点头）
- `npx skills add heygen-com/hyperframes -g -a claude-code -y` 装到 ~/.claude/skills，现在 7 → 21 个 HF 技能（新增 embedded-captions / hyperframes-audio / media-use / general-video / motion-graphics / faceless-explainer / product-launch-video / talking-head-recut 等）；CLI `npx hyperframes@latest` = 0.8.174，doctor 只缺可选项（whisper-cpp / Kokoro / MusicGen / Docker）+ 内存低。
- 旧版（含我改过的中文 description）备份在 `99_归档/hyperframes_skills_备份_20261019/`。
