# 铁律 · 按触发时机分层
> 【索引宪法 · 违反即返工】(2026-08-27 立)
> ① 一条 = 一行,以 `→ [文件]` 收尾。 写不下 = 正文该下沉,不是该换行。
> ② 禁入本文件:`task_` 号 / 具体数值(写「现拉线上」)/ 三段以上全路径 / 复盘叙事。
> ③ 加一条前先指出删哪条(合并、下沉都算)。
> ④ 作废声明写在细则文件里,索引只留现行口径。
> ⑤ 收工前量一次本文件大小,超 17KB 当场瘦身。

## 🔴🔴🔴 L-1.5 · 执行前必读路由表
> 动手前先在这张表里找到你要做的事,把对应文件打开再动。找不到对应行 = 先问,别猜。
| 我要做什么 | 先开哪个 |
|---|---|
| 任何后台写操作 | 🔴 `00_规格与参考\执行手册_后台操作_2026-08-21.md` |
| 烧验证单 | 🔴 `00_规格与参考\烧单前强制自查表_2026-08-18.md` |
| 查任何字数/字节/条数现值 | 🔴 现拉线上 config,不信记忆里的数 → [[reference-thinknova-tech-docs-index]] |
| 动平台旧线编剧/台词字数窗（自家片和 MCP 的台词长度看 current_film_rules） | [[project-thinknova-0729-screenwriter-stack]] |
| 动 grok/H3/参考图/负面词/提示词(旧管线) | [[project-thinknova-language-pack-rollout]] + [[reference-thinknova-multiref-model]] |
| 动视频工作台/长视频拼接(新管线,与旧线隔离) | 🔴 [[reference-thinknova-video-studio]] |
| 动片型/案例库/场景表 | [[project-thinknova-film-types]] ／ 短剧（S08）→ [详](project_thinknova_short_drama.md) |
| 改任何提示词(编剧/识图/画面风格/案例) | 🔴 [[feedback-prompt-conflict-and-hard-checks]] — 先扫互搏、认硬校验、opsEditable 双写 |
| 下「前台有没有X」的结论 | [[reference-thinknova-frontend-truth]] |
| 建案例 | [[feedback-case-low-coupling]] |
| 动海报场景/案例/styleRule、海报出问题 | [[project-thinknova-poster-scene-revamp]] |
| 动输出语言 | [[project-thinknova-sea-languages]] |
| **用哪个 skill / 发布跑哪个脚本** | 🔴 [[reference-skills-routing]] |
| **下方向判断 / 给老板拍板 / 否掉一条老规矩** | 🔴 先跑 `steelman` → [[feedback-thinking-protocol]] |
| YouTube 上传 / GSC / 教程页 | 🔴 → [[project-thinknova-guide-multilang]] |
| 接国内营销线的活 / 周日档·周一档 | 🔴 send_message 到「THINK NOVA marketing」→ [详](feedback_reach_sibling_sessions.md)；只给主题/受众/约束 → [详](feedback_brief_marketing_what_not_how.md) + [[feedback-boss-rulings]] |
| **改工具包 / 给技术提写稿规则** | 🔴🔴🔴 [先互相验证，过了才更新客户](feedback_toolkit_change_gate.md) |
| 技术来信 / 给技术发东西 / 国内版 | 🔴 [发技术的规矩](feedback_tech_requests_one_at_a_time.md)（老板正在聊的聊完再发）；回执 → 线上核完直接回信写漏改；新文档当天归档；老板转来=已部署；没回信 → [垃圾箱](feedback_gmail_spam_blind_spot.md)；[国内版](feedback_domestic_vs_intl_tech_flow.md) |
| 接「上次的活」 / 给海外 Codex 同步素材 | [[feedback-parallel-sessions-check-first]] ／ 素材不再传 Drive，放本机上传区后告诉总指挥 → [详](reference_drive_sync_overseas.md) |
| 战略台 / 任务清单 / 活动进日历 | 🔴 [战略台](reference_strategy_dashboard.md)；[周一活动扫描](feedback_weekly_event_scan.md) |
| 定时任务 / 心跳频率 ／ 开重活前看内存 | 🔴 [[feedback-heartbeat-not-cron]] — `7 * * * *`；重启先重建 ／ 提交余量 → [详](feedback_memory_commit_headroom.md) |
| **获客判断 / 报价** | 🔴 [现行口径](feedback_current_film_rules.md) 第三节（全自动、前置条件）；⛔ 扫 / 回 WhatsApp（11-14） |
| FB / GPT 投流 | 全部暂停，重开要老板定 |
| **谈收入 / 算转化 / 做增长判断** | 🔴🔴🔴 [收入真值](reference_thinknova_revenue_truth.md) — 大多是测试数据；付费全来自老板线下演示 |
| **说「找不到 / 没有」** | 🔴🔴🔴 [先搜会话记录](feedback_search_transcripts_too.md) |
| **转述子 agent 结论 / 下根因** | 🔴🔴🔴 [自己核一遍再报](feedback_verify_before_relaying.md) |
| 烧 agent/海报线单、写 offer/sellingPoints | 🔴 [[reference-thinknova-paths]] 09-19/09-20 段 — 输入侧红线·海报线建单配对 |
| **找对标 / 拆爆款** | 🔴🔴 [对标工具链](reference_benchmark_toolchain.md) — ⛔ 重装 yt-dlp |
| 定下一批内容 / 流量少怎么试 | 🔴 [先分析再做 + 交片自审](feedback_content_weekly_and_self_check.md)；每条 24h+48h 看数调下一条 → [详](feedback_low_traffic_24h_48h_iterate.md) |
| **出片 / 审片 / 排期 / 对外说法 / 客户 MCP 规则 / 客户安装** | 🔴🔴🔴 [现行口径](feedback_current_film_rules.md)（唯一权威，12-16 重写）；原话 → [[feedback-boss-rulings]] |

## 🔴🔴🔴 L-1 · 唯一入口:[行动闸门](feedback_action_gates.md)
六道闸依次过:**闸0 三件套** → 现状源 → 字节账 → 爆炸半径 → attemptCount → 单条验证+老板过目才铺开（平台配置 / 花钱这类；自家内容风格自己定，11-24）。
🔴🔴🔴 **闸 0(开口也算动手)= 三件套**:第一性 / steelman(给老板前必跑) / 对抗审查;说不出放弃了什么=没跑 → [详](feedback_thinking_protocol.md) [逐句筛](feedback_adversarial_review_before_reply.md)

## 🔴🔴🔴 L-0.5 · 动手前先问「有没有现成 skill/脚本」 → [场景路由表](reference_skills_routing.md)
`hyperframes`=视频/动画入口 ／ 🔴 发布走脚本+预约+一天一条，⛔ 浏览器手点 ／ ⛔ 有副作用的脚本先 `--dry`

## 🔴🔴🔴 L-0.4 · 老板口径：先看 [现行出片口径](feedback_current_film_rules.md)，原话在 [老板定调集](feedback_boss_rulings.md)（11-18 前 → archive_to_1118，只查来源）
老板新定调：同一拍追加定调集末尾 **并** 改 current_film_rules 和作废表，再同步营销线；冲突按最新。

## L0 · 每次开口/动手前
000. 🔴🔴🔴 压缩/重启后第一件事:读 `03_工作台\日报\总指挥_当前状态_滚动.md` + `未完成清单_总指挥.md` + CronList;验证通过才算完,老板问「做完没」先对照清单
00. 🔴🔴🔴 判断先开「总指挥知识库/00_总入口」→ [详](reference_commander_knowledge_base.md) ／ 写「未测」前先查库→本地产物→会话→线上实走(含手机) → [详](feedback_exhaust_own_evidence_before_untested.md)
0. 🔴🔴🔴 权威源> 我的记忆 → [详](feedback_source_truth_first_commander.md)
1. 🔴 判断时间先跑 `date` → [详](feedback_check_time_first.md) ／ 🔴🔴🔴 提议≠指令,老板的词按字面做满,⛔不许缩窄定义再报「全部完成」 → [详](feedback_dont_assume_requirements.md)
2.5 🔴🔴 例程内自己拍板,别拿老问题问老板;🔴🔴🔴 问「X 还在不在做」先 grep vault 总览 → [详](feedback_parallel_sessions_check_first.md) [详](feedback_scheduled_task_stay_in_lane.md) ／ 🔴🔴🔴 零变化≠他没干活 → [详](feedback_silence_is_not_evidence.md)
2.97 🔴🔴 自己写的注释不算规矩 → [详](feedback_self_authored_notes_are_not_rules.md) ／ 🔴🔴🔴 派子 agent 先贴 vault `子agent任务书模板_2026-09-06.md` 五行
3. 🔴 没实地用过不下判断;接口通≠功能通,必实机 → [详](feedback_understand_before_judging.md) ／ 🔴🔴🔴 placeholder≠实际行为 → [详](feedback_placeholder_is_not_behavior.md)
3.2 🔴 被「共享资源」拦两次先 `json.loads(settings.json)` 查权限文件;唯一硬墙=改自己的 settings.json → [详](feedback_retry_before_escalating.md)
3.5 🔴🔴🔴 「前台有没有X」只认商家端 config 接口,admin config 不是前台真值 → [详](reference_thinknova_frontend_truth.md) ／ 🔴🔴🔴 核界面=逐屏对要求+零基础测+390 宽全链路+8 语全查 → [详](feedback_ui_check_against_spec.md)

## L1 · 改配置/提示词前
4. 🔴 先查字段读取图,拉真实任务 input 确认字段真在 → [详](reference_thinknova_prompt_fields.md) ／ 🔴🔴🔴 字段语义不确定=先问技术 → [详](project_thinknova_0729_screenwriter_stack.md) ／ 🔴 台词出问题先查 visualHint → [详](feedback_visualhint_leaks_into_lines.md)
4.6 🔴🔴🔴 提示词有字数上限(现拉线上),关键规则前置;查「有没有某能力」读 `capability` 不拿正则猜 → [详](project_thinknova_0729_screenwriter_stack.md)
5. 🔴 指派式>禁令式；给执行线的门槛必带备用路+期限 → [详](feedback_directive_over_prohibition.md) ／ 🔴🔴 文案主语是机器=返工 → [详](feedback_customer_view_not_machine_view.md)
6. 🔴 落库≠送达 → [详](feedback_evidence_standard.md) ／ 🔴🔴 ⛔`opsEditable.stagePromptPresets.image_to_video` 写不进 ／ 🔴🔴🔴 grok 混语言=只剩 BGM → [详](project_thinknova_language_pack_rollout.md)
7. 🔴🔴🔴 改提示词前读九条 → [详](feedback_prompt_change_hard_rules.md) ／ 全量=逐字查全部字段 → [详](feedback_boss_rulings.md) ／ 验收先有基线、人眼验 → [详](feedback_evidence_standard.md) ／ 交付件=能直接发 → [详](feedback_deliverable_is_postable.md)
8. 范围边界必写反向+双向验收 → [详](feedback_tech_doc_checklist.md) ／ 🔴 动前端读的字段先改一条、验过再铺开 ／ 🔴🔴🔴 报技术单前先穷举自己这一侧 → [详](feedback_tech_doc_checklist.md)
8.5 🔴🔴🔴 案例三条:名实一致、素材必须真有、改一个只影响一个 → [详](feedback_case_name_matches_output.md) [详](feedback_case_change_no_blast_radius.md) ／ 🔴🔴 加行业/场景先翻技术文档 → [详](project_thinknova_brand_product_industry.md)
8.7 🔴🔴🔴 案例 PUT=整体覆盖(全字段) → [详](feedback_boss_rulings.md) ／ 🔴🔴🔴 列表接口先读 `pagination.total`,pageSize 上限现拉 → [详](reference_thinknova_option_scene_rules.md) ／ 🔴🔴 中间态≠跑通,只认终态
8.8 🔴🔴 工作台:提示词上限按**字节**算(现拉线上)、规矩前置、voiceover 不许写正脸说话 → [详](reference_thinknova_video_studio.md) ／ 🔴🔴 写入走 `x-csrf-token` → [详](reference_thinknova_paths.md)

## L2 · 烧单核验时
8.9 🔴🔴 烧单前报客户视角五要素 → [详](feedback_burn_report_format.md) [详](feedback_evidence_standard.md)
9. 🔴 逐帧通看+量死寂,单帧截图=假结论 → [详](feedback_evidence_standard.md) ／ 🔴 烧完验三件:`task.model`/编剧 source/字数 → [详](project_thinknova_0729_screenwriter_stack.md)

## L3 · 给技术发文档前
12/14. 🔴🔴🔴 给技术前先自审：自己这侧穷尽+线上逐条核+只发未修，做成可转发一段话；提示词能管的⛔报技术 → [自检](feedback_tech_doc_checklist.md) [规范](reference_tech_doc_submission_spec.md) [10-19](feedback_prompt_issues_never_to_tech.md)

## L4 · 汇报沟通时
16/18. 每轮说清「验收什么+做了什么」 → [详](feedback_communication_principles.md) [plan](feedback_questions_via_plan_mode.md) [新鲜度](feedback_data_freshness_framing.md)

## L5 · 环境红线(违反 = 事故)
20. 🔴 对外发送被拦=自动模式分类器 → [详](feedback_auto_mode_blocks_outbound.md) ／ 🔴 密钥不外发不打印;按 PID 杀进程 → [详](feedback_kill_python_scope.md) ／ 🔴🔴 外发前扫 `LTAI`/`AKID`/`Signature=` ／ 🔴🔴🔴 heredoc 吃反斜杠,路径用正斜杠 → [详](feedback_no_backslash_in_heredoc.md)
22. 🔴 线上 config=唯一真值,禁种子覆盖 → [详](feedback_dont_edit_prod_config_structure.md) ／ 🔴🔴 上下文唯一杠杆=减少往返:一段 JS 干完一整套只回摘要 → [详](feedback_context_budget_discipline.md)
23. 记忆只留当前状态 → [详](feedback_memory_keep_current.md) ／ 🔴 规则写 WHAT+DONE → [详](feedback_rule_hygiene.md);老板发的提示词当天归档 → [详](reference_prompt_library.md) ／ 🔴 归因只记来源事故不记谁抓谁 → [详](feedback_attribution_record_source_not_who.md)
---

# 用户与沟通
- 🔴 [AgentMemoryVault](reference_agent_memory_vault.md) — 开工 pull,收工只 add 自己的并验远端
- [用户画像](user_profile.md) ／ [团队成员：转来的截图是团队决定](user_team_members.md) ／ [签约主体](reference_company_entity.md)
- 🔴🔴🔴 [不再和 Muse 对接，用 Duet](feedback_read_muse_sheet_every_beat.md) — 12-16 老板定；⛔ 读写 Muse 表，要老板定的事写进本会话收尾
- 🔴🔴🔴 [回复老板一律中文](feedback_reply_in_chinese.md) — 含工具调用之间的每一句进度说明
- 🔴 [Yiping 课程 40%](project_course_promoter_yiping.md)／[课程现状](project_course_1121_status.md)／🔴🔴 [只定规矩不下场](feedback_commander_sets_rules_lines_execute.md)／[海报生图](feedback_poster_use_generated_image.md)
- 🔴🔴🔴 [⛔ import 一次性脚本借函数](feedback_no_import_scripts_for_functions.md) — 要用就复制函数
- 🔴🔴 [⛔ 一直新开 Chrome](feedback_chrome_no_new_window.md) — 先看已有标签再用；没有 Claude 标签组时只开 1 个并一直复用
- 🔴🔴🔴 [文件放哪](feedback_file_placement.md) — 桌面=`D:\SamsoData\Desktop`；只放成片/成图；视频当场 SendUserFile → [详](feedback_send_videos_in_chat.md)

# ThinkNova(实体店内容 SaaS)

### 动手前必背
- 🔴🔴🔴 [编剧层现状源](project_thinknova_0729_screenwriter_stack.md) — 动编剧/长度/台词/烧验第 0 步;`lineValidation`=全片总计、且校验的是剥掉声线外壳后的字数
- 🔴🔴 [技术文档索引](reference_thinknova_tech_docs_index.md) / [模型台账](reference_thinknova_multiref_model.md)
- 🔴🔴 [提示词字段读取图](reference_thinknova_prompt_fields.md) / [场景·选项·案例写入路由](reference_thinknova_option_scene_rules.md)
- 🔴 [两条管线](reference_thinknova_pipeline_flow.md) / [提示词架构](reference_thinknova_prompt_architecture.md) / [Grok 红线](reference_grok_content_policy.md) / [权限地图](reference_thinknova_config_powers.md) / [路径](reference_thinknova_paths.md)

### 现行状态(索引只写「什么时候看哪个」,事实在文件里)
- 🔴🔴🔴 [国内营销线](project_thinknova_marketing.md)(主战场;出稿跑 `_check_*.py`) ／ [发布与渲染的坑](reference_publish_ops_gotchas.md) ／ [出镜头](reference_studio_shots_for_marketing.md) ／ [小红书](project_thinknova_xhs_line.md)
- 🔴🔴🔴 [客户 AI 出片质量](project_customer_toolkit_quality.md) — 动工具包/客户 AI 规矩前必读；自家片的改进当天进同步表（现行口径第 0 条）；[实测线](project_customer_test_line_1110.md)（Codex 模拟每步新会话、客户做法问技术 → [详](feedback_codex_sim_lean_sessions.md)） ／ [配乐工具](reference_audio_toolkit.md) ／ [配音（只给旁白长片和教程）](reference_voice_clone_pipeline.md)
- 🔴🔴 [内部成本 / 积分 / 大使佣金](project_thinknova_pricing_ambassador.md)（对外报价看现行口径第三节）
- 🔴🔴🔴 后台接口在 `api.thinknova.top` 同源页跑 fetch（cookie 鉴权）→ [详](reference_thinknova_paths.md)
- 🔴 任务总表 → `03_工作台\任务总表_总指挥.md`
- 按需查：[博客](reference_thinknova_blog_ops.md) / [首页灵感库](reference_thinknova_home_inspiration_library.md) / [扫码发布](reference_thinknova_publish_schemes.md) / [取证接口](project_thinknova_storyboard_test.md) / [旧线 Agent](project_thinknova_offline_agents.md) / [HyperFrames 坑](reference_hyperframes_production.md) / [抖音封面](reference_douyin_cover_benchmark.md) / [文案 skill 库](reference_content_skills_dbskill_agentmotion.md)

### 内容与产品规矩
- [零动脑](feedback_thinknova_zero_brain_northstar.md) / [不做合规](feedback_thinknova_content_not_compliance.md) / [烧单分工](feedback_thinknova_burn_division.md) / [花积分上限](feedback_burn_budget_weekly_cap.md) / [案例双查](feedback_case_gap_dual_check.md)
- 🔴🔴 [案例一律低耦合](feedback_case_low_coupling.md) — 建案例前必读,新建必过 3 条自检

# 商务与融资
- 🔴🔴🔴 [邮件线](project_overseas_email_outreach.md) — 现在停发（STOP），重开只有老板能定
- 🔴🔴 [商业计划书 / 投资人线](project_thinknova_investor_plan.md) — 谈之前必读，内部件不外发 ／ [活动线](project_thinknova_sg_events.md) ／ [对标 quantv](reference_competitor_quantv_playbook.md)

# 其他
- 🔴🔴 入口=本机 `README_从这里开始.md`+Obsidian「① 从这里开始」;归档=移动不删
- [数据路线 11-22](project_thinknova_data_strategy_1122.md) — 改计划书 / 隐私协议前必读
- 休眠：[Compass](project_compass.md)/[鞋包](project_sg_footwear_proposal.md)/[数学课](project_kid_math_tutoring.md)·[路线](reference_kid_math_roadmap.md)
- [直播口径（直播已暂停）](feedback_livestream_positioning.md) ／ [占电脑的活 02:00 后](feedback_boss_computer_and_review.md)
- [活动报名我来填](feedback_event_registration_i_fill.md) — 免费表直接交；收费/建号/验证码停下报
