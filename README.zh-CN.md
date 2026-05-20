# 可编辑 PPTX 制作 Skill

[English README](README.md)

这是一个可复用的 Codex skill，用于制作可编辑、可直接展示的 PowerPoint。它面向希望用 Codex 生成 `.pptx` 的开发者、学生、分析师和团队：最终文件中的文字、形状、图表式元素、图片都应尽量保持可编辑，而不是整页截图或不可修改的图片。

## 这个 Skill 能做什么

`editable-pptx-production/` 可以帮助 Codex：

- 根据大纲和源材料生成精修后的 `.pptx`。
- 保持标题、正文、指标卡、流程图、示意图和说明文字可编辑。
- 将可选图片或截图作为独立图片对象插入，方便移动、裁剪、替换。
- 在交付前渲染预览图并进行 layout 质检。
- 避免常见问题，例如字体太小、文字溢出、整页图片导出、把制作备注写进正式页面。

## 预期输入

该 skill 是通用的。一个项目可以提供以下全部或部分输入：

- **演示简报**：听众、目的、时长、页数、语气、语言、输出文件名。
- **PPT 大纲**：页面顺序、每页标题或结论、主要内容、证据对象。
- **源材料**：笔记、文档、数据摘要、产品说明、研究结果、代码引用、业务背景。
- **证据材料**：数字、表格、对比、引用、图示、图表或其他支撑页面结论的事实。
- **可选视觉素材**：图片、截图、Logo、示意图、生成图片、界面截取图。
- **约束条件**：品牌风格、模板要求、必须使用的素材、禁用措辞、可读性要求。

除了需要有足够内容定义 PPT 之外，没有强制要求必须提供某一种材料。图片和截图都是可选能力。

## PPT 大纲要求

建议先提供大纲，或者先让 Codex 生成大纲，再进入 PPTX 制作。一个好用的大纲通常包含：

- PPT 标题和目标听众。
- 页数或预计汇报时长。
- 页面列表，每页一个明确目的或结论。
- 每页的关键内容和支撑证据。
- 期望输出路径和文件名。
- 可选图片说明：哪些页面需要图片、图片应展示什么、图片文件应放在哪里。

如果项目涉及图片，建议使用独立素材目录，例如：

```text
presentation_assets/
  images/
  screenshots/
  image-plan.md
```

大纲中应说明图片意图，而不是把制作说明写进最终页面正文。例如，大纲可以写“第 5 页使用产品界面图证明工作流可用性”，最终页面不要出现“这里放截图占位”这类文字。

## 输出

一次完整使用后，理想输出包括：

- 一个最终可编辑 `.pptx` 文件。
- 可编辑的页面文字、形状、说明文字、指标卡、示意图和流程图。
- 可选图片以独立图片对象插入，后续可移动、裁剪、替换。
- 使用 Presentations 工作流时生成的预览图、contact sheet、layout JSON 和 manifest 等临时质检产物。
- 质检结果：确认页数、媒体对象数量、可编辑文本对象和 layout 检查情况。

临时产物建议放在自动生成的工作目录中，例如：

```text
outputs/<thread-id>/presentations/<task-slug>/
```

面向用户的输出目录里只放最终交付物。

## 工作流原理

该 skill 的核心流程是：

1. 读取简报、大纲、约束条件和源材料。
2. 将需求转化为面向听众的展示故事。
3. 建立 claim spine：每页一个目的或结论，并配一个主要证据对象。
4. 判断哪些视觉素材是必须的，哪些只是可选增强。
5. 使用可编辑文本、形状、示意图和独立图片对象构建 PPT。
6. 渲染每页预览图，检查整套 contact sheet。
7. 运行 layout 检查，修复文字溢出、重叠、过小和容器太紧等问题。
8. 扫描页面可见文字，清理占位符、讲稿提示、内部流程说明等元话语。
9. 交付前检查 `.pptx` 包结构。

## 涉及工具

优先工具：

- Codex `Presentations` plugin / artifact-tool：用于构建可编辑 PPTX。
- `build_artifact_deck.mjs`：导出 PPTX、预览图、layout JSON 和 contact sheet。
- `check_layout_quality.mjs`：检查文字重叠、溢出和版式问题。
- `render_artifact_slide.mjs`：用于单页迭代。
- Codex Desktop 的 `load_workspace_dependencies`：定位内置 Node.js 和 Python。
- Playwright 等浏览器自动化工具：当需要从本地应用或网页获取视觉素材时使用。

备选方案：

- artifact-tool 不可用时，可以用 `pptxgenjs` 生成较简单的可编辑 PPTX。
- 无法自动获取图片时，可以手动准备素材，但大纲中应写清楚素材计划。

如果可编辑性很重要，不建议使用 Markdown-to-PPT 或整页图片导出作为最终方案。

## 如何使用

复制 skill 到项目本地 Codex skills 目录：

```powershell
New-Item -ItemType Directory -Force .codex\skills
Copy-Item -Recurse experience\editable-pptx-production .codex\skills\
```

也可以复制到全局 Codex skills 目录：

```powershell
Copy-Item -Recurse experience\editable-pptx-production $env:USERPROFILE\.codex\skills\
```

然后让 Codex 调用：

```text
请使用 $editable-pptx-production，根据我的 PPT 大纲和源材料生成一个可编辑、可直接展示的 PPTX。
```

如果 PPT 涉及图片：

```text
请使用 $editable-pptx-production。先生成包含可选图片计划的 PPT 大纲，再制作可编辑 PPTX。图片素材放在 presentation_assets/images/ 下。
```

skill 主体位于 `editable-pptx-production/SKILL.md`。详细说明拆分在：

- `references/workflow.md`
- `references/tooling.md`
- `references/qa-checklist.md`

