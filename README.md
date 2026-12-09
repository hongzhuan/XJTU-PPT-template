# XJTU 汇报模板 v2

一套面向科研、技术和项目汇报的可编辑 PowerPoint 版式。44 个示例页涵盖流程、架构、对照和多图展示，共用西安交通大学校园底图、校徽、蓝色一级标题和页眉横杠。示例里的研究主题、文字和配图可随本次汇报材料替换。

## 安装并使用 Agent Skill

1. 克隆仓库或下载 ZIP，将整个 [`skills/xjtu-ppt-template/`](skills/xjtu-ppt-template) 目录放入所用 Agent 应用的技能目录。保留目录名和内部结构，以便读到配套的 `layouts.json` 和 `assets/` 中的 PPTX。
2. 按应用的方式启用 `xjtu-ppt-template`，然后提交汇报材料。可以直接说「用 `xjtu-ppt-template` Skill，把附件做成 8 页可编辑的课题汇报 PPTX。」

技能入口是 [`SKILL.md`](skills/xjtu-ppt-template/SKILL.md)。宿主需支持加载 Agent Skills，生成演示文稿还需有编辑和另存 PPTX 的能力。[Agent Skills 规范](https://agentskills.io/specification)

项目内安装时，可将整个目录复制到 Codex 项目的 `.agents/skills/` 或 Claude Code 项目的 `.claude/skills/`。在 Codex 中可用 `$xjtu-ppt-template`，在 Claude Code 中可用 `/xjtu-ppt-template`。[Codex 技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Claude Code 技能文档](https://code.claude.com/docs/en/skills#where-skills-live)

## 仓库文件

| 文件 | 用途 |
| --- | --- |
| [独立 Skill 目录](skills/xjtu-ppt-template) | 包含 `SKILL.md`、逐页索引和可编辑的 PowerPoint 模板，可整目录安装。 |
| [PowerPoint 模板](template/xjtu-report-template-v2.pptx) | 44 页可编辑源版式，每页含选版标识及使用备注。 |
| [AGENTS.md](AGENTS.md) | 给 Agent 的选版、图文替换和验收步骤。 |
| [layouts.json](layouts.json) | 按原 PPTX 页码排列的逐页索引，记录内容结构、图组和图位、关系及替换说明。 |

## 直接把模板交给 Agent

应用不支持安装 Skill 时，可把仓库根目录的 `AGENTS.md` 作为操作说明交给 Agent。

1. 把仓库链接、本次汇报材料和下方提示词交给 Agent。如果它无法访问仓库，可把模板、`AGENTS.md` 和 `layouts.json` 一起上传。私有仓库需有相应读取权限。
2. 提供主题、听众、时长或页数，以及正文、数据和配图。已知哪张图用在哪一节时，在材料中注明。
3. 让 Agent 按内容匹配源版式后制作新 `.pptx`。需要先讨论结构时，在提示词里加一句“先给逐页大纲和源版式页码，确认后再出稿”。

```text
使用本仓库的 XJTU 汇报模板 v2 制作一份可编辑 PowerPoint。
先读 AGENTS.md 和 layouts.json，再从 template/xjtu-report-template-v2.pptx 选页。
主题：[本次汇报主题]
听众与场合：[听众及使用场景]
篇幅：[时长或目标页数]
正文、数据、配图：[见附件，注明必须保留的内容]
按内容块、图组和逻辑关系选页。用本次素材替换示例标题、文字和图片，
同步核对图注与连线。保留校版母版和原生可编辑对象，使用微软雅黑，至少 14 磅。
删除正式稿中的选版标识和模板用备注。检查渲染效果，另存为新 .pptx。
```

支持读取仓库和编辑 PPTX 的工具即可使用这套文件。若 Agent 只能处理文本，可先让它输出逐页选版和图文替换清单，再在 PowerPoint 中复制选中的源页完成替换。渲染环境应有微软雅黑，以核对字体、换行和排版。

## 如何选页

例如，有三个并列模块围绕同一研究主题，另有左右两组支撑图片，可选第 3 页“三角形框架”。要上方展示三列对照、下方列五份图证，可看第 38 页。先看图文关系是否匹配，再核对图位和文字容量。

索引里的 `slide` 对应模板的页码，从 1 开始。`pictureGroups` 是语义图组数，`replaceablePictureSlots` 是可独立替换的图片对象数。第 26 页的 1 组配图由原生形状构成，`nativeIllustrationGroups` 为 1，图片对象为 0。第 43 页的 5 组配图含 6 个图片对象。`fit`、`structure`、`relation` 和 `mapping` 分别说明应用场景、分区、逻辑和图文如何配对。

## 分享到 GitHub

将本目录内容放入目标仓库，保留相对路径，即可让有读取权限的其他 Agent 使用。模板约 15.7 MiB，可以用常规 Git 跟踪，也在 GitHub 网页上传的单文件限制以内。[GitHub 文件大小限制](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)

模板含校徽、校园底图和来源各异的示例配图。公开发布前请核对这些素材的分发授权。仓库的访问权限与素材本身的授权分别处理。
