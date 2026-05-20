---
name: editable-pptx-production
description: Create, revise, and QA polished editable PowerPoint/PPTX decks from presentation briefs, outlines, source materials, evidence, and optional visual assets. Use when Codex needs to make a presentation-ready deck with editable text/shapes, optional movable images, narrative cleanup, layout checks, and final PPTX verification.
---

# Editable PPTX Production

Use this skill to turn a presentation brief, outline, and source materials into a presentation-ready editable PPTX. The goal is not a flattened image deck or Markdown export: text must be editable, diagrams should be native shapes, optional images should remain movable objects, and the final deck should survive a real presentation.

## Core Rule

Separate private production notes from audience-facing slide copy.

Never put visible text like `image placeholder`, `screenshot placeholder`, `demo suggestion`, `speaker note`, `grading rubric`, `评分点回扣`, `图片占位`, `建议截图`, or `讲解重点` into the final deck. Convert those notes into a claim the audience should hear, or omit them.

## Load References

Read only what is needed:

- For the end-to-end build sequence, read [workflow.md](references/workflow.md).
- For tools, editable PPTX construction, and fallback choices, read [tooling.md](references/tooling.md).
- Before delivery, read [qa-checklist.md](references/qa-checklist.md).

## Input Contract

Collect these inputs before building:

- Brief: audience, purpose, duration, slide count, language, tone, and delivery target.
- Outline: slide order, title/claim per slide, main content, and proof object per slide.
- Source materials: notes, documents, data summaries, product details, research, code references, or business context.
- Evidence: numbers, tables, comparisons, quotes, diagrams, charts, or other factual support.
- Optional visual assets: images, screenshots, logos, diagrams, generated illustrations, UI captures, or icons.
- Constraints: brand/style rules, required template, forbidden wording, accessibility/readability needs.

Only enough material to define the deck is mandatory. Images and screenshots are optional.

## Outline Contract

If no clear outline exists, create one before building the PPTX. The outline should include:

- Deck title, target audience, and output filename/path.
- Slide count or target duration.
- Slide list with one purpose or claim per slide.
- Key content and evidence for each slide.
- Optional image plan: which slides need visual assets, what each image should show, and where image files should be stored.

If images are needed, prefer a dedicated asset directory such as `presentation_assets/images/` plus a small `image-plan.md`. Never put placeholder instructions into final visible slide text.

## Output Contract

Deliver a final `.pptx` with:

- Editable titles, bullets, captions, metric cards, diagrams, and flow blocks.
- Optional images inserted as separate movable image objects.
- One clear claim or purpose per slide.
- No visible production notes or internal rubric bookkeeping.
- Rendered preview/contact-sheet QA before completion.
- Package checks confirming slide count, media count, and text objects.

Keep scratch files under a temporary workspace such as `outputs/<thread-id>/presentations/<task-slug>/`. Keep only final deliverables in the user-facing output directory.

## Build Strategy

1. Map requirements to a narrative spine. Convert rubric items into presentation sections without displaying the rubric as bookkeeping.
2. Create a slide list where each slide has a claim, proof object, and audience-facing support note.
3. Lock a design system: readable title/body sizes, stable colors, consistent footer/page marker, and visual asset crop rules.
4. Build with an editable presentation workflow. Prefer the Presentations plugin/artifact-tool when available; use `pptxgenjs` only as a fallback.
5. Render every slide and inspect the contact sheet. Fix small text, cramped boxes, repeated layouts, and overflow.
6. Scan visible slide text for meta language and internal labels.
7. Verify the PPTX package and only then report completion.

## Design Defaults

- Use 16:9 slides, usually `1280x720` in artifact-tool coordinates.
- Use a minimum effective size of about 34px for claim titles, 17px for subtitles, and 15px for body text; reserve smaller type for quiet footers only.
- Prefer concise text over shrink-to-fit.
- Use native shapes for flows, metric cards, and diagrams.
- Use optional images as evidence or context, not as the whole slide.
- Avoid overloading slides with multiple images unless the slide is explicitly a comparison, gallery, or closing collage.

## Failure Modes To Catch

- Final slide body contains production notes, placeholders, or speaker instructions.
- Text boxes overflow or become too small after export.
- The deck is a set of flattened slide images.
- Images are embedded as part of a full-slide bitmap rather than movable objects.
- The deck mentions grading criteria mechanically instead of telling a story.
- The conclusion uses internal phrases like `评分点回扣` instead of audience-facing value.
- Tool, method, evidence, or implementation choices are missing when requirements care about them.

## When To Direct-Edit PPTX

Directly edit the PPTX only for a one-off typo or small visual nudge. If the issue is systemic, such as small fonts, overflow, wrong slide language, missing requirement coverage, or image handling, update the generation source/workflow and re-export the deck.
