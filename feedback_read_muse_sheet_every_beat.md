---
name: feedback-read-muse-sheet-every-beat
description: 心跳每拍必须读 Muse 共用待办表的新行（Muse 把老板口述的指示写给总指挥）；12-02～03 漏读两天被老板问「你没看 muse 和你说什么嘛」
metadata:
  node_type: memory
  type: feedback
  originSessionId: a7ce8cc5-f7ee-4a2b-ade7-d57f2d170e17
  modified: 2026-12-03T10:29:01.896Z
---

心跳每拍除了邮箱、线上版本，**必须读「Frey 待办（总指挥 × Muse 共用）」表的新行**，把负责人是「总指挥」的待办当成老板的指示照办，办完回写状态（规程见 `03_工作台/待办同步/同步规则_总指挥与Muse.md`，心跳规程第 27 行）。

**Why:** 老板在外面时是口头跟 Muse 说，Muse 记进表里交代给总指挥（例：12-02 SME Summit 参展价格、小型展会收参展信息的规矩；12-03 回 NUS 说明项目已更新）。12-02、12-03 我的心跳只查了邮箱和版本，两天没读表，老板 12-03 19:0x 问「你现在没看 muse 和你说什么嘛」。

**How to apply:**
- 读法：Drive 连接器 `download_file_content`（fileId `1DqUQ5tMExMzm6mQviynTncKM_j6G1gfVVy4moAdvxjg`，exportMimeType `text/csv`）拿全表，用 Python 读；⛔ 只用 `read_file_content`（它只显示到 60 行左右，后面的新行看不到）。
- 每拍对比上一拍读到的最后编号，只看新行和「负责人 = 总指挥、状态 = 待办」的行。
- 对外发信（客户、学校、合作方）会被自动审批拦下：存成老板 Gmail 草稿，告诉老板去点发送；⛔ 绕开。
- 回写表要用前台浏览器（Drive 连接器写不了内容）；Chrome 没连上时记进台账，下次能连再写。
- 相关：[[reference-strategy-dashboard]]
