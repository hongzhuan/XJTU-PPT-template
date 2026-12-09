---
name: xjtu-ppt-template
description: Create or plan an editable PowerPoint using XJTU Report Template v2. Use when the user requests XJTU汇报模板-v2, 西安交通大学汇报模板, or asks to match supplied research or technical content to this template's 44 slide layouts. Select slides by structure, evidence slots, and logical relationships, then replace sample content with the user's material.
---

# XJTU 汇报模板 v2

用本 Skill 的可编辑版式制作或规划西安交通大学科研、技术和项目汇报。先读[版式索引](layouts.json)，再检查 [PowerPoint 模板](assets/xjtu-report-template-v2.pptx)中的候选页和备注。索引中的 `template.file` 相对于本 Skill 目录。成品另存为新文件。

## 选择源版式

1. 根据用户提供的主题、听众、篇幅、内容、数据和配图安排汇报顺序。关键事实或证据图缺失时标明待补，或问清会影响结果的问题。用已提供的材料填充内容位。
2. 对每页匹配主体分区、配图、图文归属及并列、对照、递进、依赖或反馈关系。索引的 `slide` 是从 1 开始的源页码，`fit`、`structure`、`relation` 和 `mapping` 分别说明适用内容、布局、关系和替换对应。
3. 区分 `pictureGroups` 和 `replaceablePictureSlots`。第 26 页有一组原生示意图和零个独立图片对象。第 43 页的五个图组含六个独立图位。第 38 页上半部是原生表格，下方五个图位分别对应五张图卡。
4. 为所选页建立对应关系，包括源页码、标题、各分区文字、每组图片和图注、需要调整的箭头。用户只要大纲时，交付该清单。用户明确要求先确认时，在确认后制稿。

## 编辑 PowerPoint

1. 在可保留原生对象的 PPTX 编辑环境中，从源文件复制所选页及其母版和版式。保留 16:9 页幅、校园底图、右上校徽、页眉横杠和可编辑的蓝色一级标题。文字、形状、箭头和表格保留为 PowerPoint 对象，配图可单独替换。
2. 将示例标题、正文、数据和图片替换为本次内容。换图时更新对应图注和来源。根据新内容核对箭头的方向、起终点和标签。文字用微软雅黑，至少 14 磅。若内容超出版式容量，优先精简、改选或拆页。
3. 按汇报顺序保留所选页，移除名为“选版标识（正式稿删除）”的页底对象和用于选版的模板备注。保留本次需要的讲者备注。导出可编辑的 `.pptx`。

## 检查与交付

- 重新打开成品，确认页序、图文对应、箭头方向和对象的可编辑性。逐页渲染，核查母版、文字截断、图片裁切与重叠，排查遗留的示例内容和选版标识。
- 当前工具只能读取时，交付源页选择和逐页替换清单，说明还需 PPTX 编辑工具。可编辑但无法渲染时，完成可行的结构检查，并在交付时说明视觉检查的限制。
