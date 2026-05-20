# PPTX QA Checklist

Run this checklist before calling the deck finished.

## Visual QA

- Contact sheet shows a coherent visual system.
- No three consecutive slides use the exact same layout rhythm.
- Titles are claims, not generic topics.
- Each slide has one main purpose and one dominant proof object.
- Required images, if any, are readable at presentation size.
- Font sizes are classroom-readable.
- Text is not cramped against box edges.
- No visible text overflows its container.
- Footer/page marker style is consistent.

## Content QA

- Requirements/evaluation criteria are covered through audience-facing content.
- The first content slide includes a real problem or decision context.
- Method, evidence, or reasoning is explained with enough specificity for the audience.
- Visual design choices explain why the selected layout/chart/diagram fits the message.
- Tool, product, process, or implementation details are included when the brief requires them.
- Conclusion summarizes audience-facing value, not internal bookkeeping.
- All numbers, claims, and citations match source materials.
- Unverified names, identities, or labels are not invented.

## Editability QA

- Text is editable, not rasterized.
- Flow diagrams and metric cards are editable shapes/text.
- Optional images are separate movable image objects.
- No slide is just a full-slide image unless explicitly approved.
- The deck can be copied slide-by-slide into another deck.

## Mechanical QA

Check the generated layout JSON:

```powershell
node "<presentations-skill>/scripts/check_layout_quality.mjs" `
  --layout "outputs/<thread-id>/presentations/<task-slug>/layout" `
  --warn-only `
  --min-gap 10
```

Expected result before delivery:

```text
Checked <n> layout file(s): 0 error(s), 0 warning(s).
```

Check the PPTX package:

- Expected slide XML count equals slide count.
- Media count is plausible and no media entry is empty.
- Text run count is nonzero and reflects editable text.

Scan visible slide text for banned production/meta language:

```text
图片占位, 截图占位, 建议截图, 讲解重点, 备注, 评分点, 得分点, 回扣,
image placeholder, screenshot placeholder, demo suggestion, speaker note, grading rubric
```

Zero matches is ideal. If a word is intentionally part of final audience-facing content, manually verify it is not a production note.

## Common Fixes

- Small text: shorten copy and increase font size rather than relying on shrink-to-fit.
- Overflow: enlarge container, reduce lines, or split content.
- Weak opening: add a problem/decision slide before methodology.
- Missing required method/tool story: add a method, workflow, tools, or architecture slide.
- Rubric language visible: translate it to project value language.
- Image-only deck: rebuild charts, captions, and explanations as editable objects.
