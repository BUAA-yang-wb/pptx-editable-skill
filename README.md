# Editable PPTX Production Skill

[中文说明](README.zh-CN.md)

This repository contains a reusable Codex skill for producing editable, presentation-ready PowerPoint decks. It is intended for developers, students, analysts, and teams who want Codex to turn structured presentation materials into a `.pptx` file whose text, shapes, diagrams, and images remain editable.

## What This Skill Does

`editable-pptx-production/` helps Codex:

- Build a polished `.pptx` from an outline and source materials.
- Keep slide text, shapes, metric cards, diagrams, and captions editable.
- Insert optional images or screenshots as separate movable objects.
- Render previews and run layout QA before delivery.
- Avoid common failures such as tiny fonts, text overflow, full-slide image exports, and visible production notes.

## Expected Inputs

The skill is intentionally generic. A project may provide all or only some of these inputs:

- **Presentation brief**: audience, purpose, duration, slide limit, tone, language, and output filename.
- **PPT outline**: slide order, slide titles or claims, main content, and expected proof objects.
- **Source materials**: notes, documents, data summaries, product details, research results, code references, or business context.
- **Evidence**: numbers, tables, comparisons, quotes, diagrams, charts, or other facts that should support slide claims.
- **Optional visual assets**: images, screenshots, logos, diagrams, generated illustrations, or UI captures.
- **Constraints**: brand style, template requirements, must-use assets, forbidden wording, accessibility/readability needs.

No single input type is mandatory except enough content to define the deck. Images and screenshots are optional.

## PPT Outline Requirements

For best results, provide or ask Codex to create an outline before generating the deck. A useful outline should include:

- Deck title and target audience.
- Slide count or expected duration.
- Slide list with one purpose or claim per slide.
- Key points or evidence for each slide.
- Desired output path and filename.
- Optional visual plan: which slides need images, what each image should show, and where image files should live.

If images are involved, use a dedicated asset directory such as:

```text
presentation_assets/
  images/
  screenshots/
  image-plan.md
```

The outline should describe image intent, not put production notes into final slide copy. For example, write `Slide 5 uses product UI capture to prove workflow usability` in the outline, not `put screenshot placeholder here` in the final deck.

## Outputs

A successful run should produce:

- A final editable `.pptx` deck.
- Editable slide text, shapes, captions, metric cards, diagrams, and flow blocks.
- Optional images inserted as separate movable image objects.
- Scratch previews, contact sheets, layout JSON, and manifests when using the Presentations workflow.
- QA results confirming slide count, media count, editable text objects, and absence of layout errors.

Scratch outputs should stay under a generated workspace such as:

```text
outputs/<thread-id>/presentations/<task-slug>/
```

Only final deliverables should be placed in the user-facing output directory.

## Workflow Principles

The skill follows this high-level workflow:

1. Read the brief, outline, constraints, and source materials.
2. Convert requirements into an audience-facing story.
3. Build a claim spine: each slide has one purpose and one proof object.
4. Decide which visuals are required and which are optional.
5. Build the deck using editable text, shapes, diagrams, and separate image objects.
6. Render slide previews and inspect the contact sheet.
7. Run layout checks for overflow, overlap, cramped text, and unreadable type.
8. Scan visible slide text for placeholders, speaker notes, and internal process language.
9. Verify the `.pptx` package before delivery.

## Tools

Preferred tools:

- Codex `Presentations` plugin / artifact-tool for editable PPTX construction.
- `build_artifact_deck.mjs` for PPTX export, previews, layout JSON, and contact sheets.
- `check_layout_quality.mjs` for text overlap, overflow, and layout QA.
- `render_artifact_slide.mjs` for per-slide iteration.
- `load_workspace_dependencies` in Codex Desktop to locate bundled Node.js and Python runtimes.
- Browser automation, such as Playwright, when visual captures from a local app or webpage are needed.

Fallbacks:

- `pptxgenjs` can be used for simpler editable PPTX generation if artifact-tool is unavailable.
- Manual image capture is acceptable when automated capture is unavailable, but the outline should include an asset plan.

Avoid Markdown-to-PPT or full-slide image exports when editability matters.

## How To Use

Copy the skill into a project's local Codex skills directory:

```powershell
New-Item -ItemType Directory -Force .codex\skills
Copy-Item -Recurse experience\editable-pptx-production .codex\skills\
```

Or copy it into your global Codex skills directory:

```powershell
Copy-Item -Recurse experience\editable-pptx-production $env:USERPROFILE\.codex\skills\
```

Then ask Codex to use it:

```text
Use $editable-pptx-production to create an editable presentation-ready PPTX from my outline and source materials.
```

For a deck with images:

```text
Use $editable-pptx-production. First create a PPT outline with an optional image plan, then build an editable PPTX. Put image assets under presentation_assets/images/.
```

The skill body lives in `editable-pptx-production/SKILL.md`. Detailed guidance is split into:

- `references/workflow.md`
- `references/tooling.md`
- `references/qa-checklist.md`

## Open Source Notes

This skill is project-agnostic. It does not assume a specific domain, data source, application type, or visual asset set. Its reusable value is the workflow: outline-first planning, editable PPTX construction, optional asset handling, and mechanical QA before delivery.
