# Editable PPTX Production Workflow

## 1. Source Audit

Read the minimum source set needed for the deck:

- Presentation brief or requirements.
- Existing outline, if any.
- Source materials such as notes, documents, product details, research, or data summaries.
- Evidence such as numbers, tables, comparisons, quotes, diagrams, or charts.
- Optional visual asset plan and existing images.
- Constraints such as brand style, template, accessibility, forbidden wording, or delivery format.

Create a short source map:

| Input | Role |
| --- | --- |
| Brief | Defines audience, purpose, timing, and delivery |
| Outline | Defines slide order and expected story |
| Source materials | Provide content and context |
| Evidence | Supports slide claims |
| Optional assets | Provide visual proof or atmosphere |
| Constraints | Define style, format, and limits |

Do not read huge raw files unless the deck requires new calculations. Prefer summaries, curated excerpts, or already processed evidence.

## 2. Outline First

Do not jump straight into PPTX generation when the story is unclear.

A reusable outline should include:

- Deck title and audience.
- Slide count or target duration.
- Slide order.
- One claim or purpose per slide.
- Key content and evidence for each slide.
- Proof object per slide: text block, metric card, table, chart, diagram, image, or comparison.
- Optional image plan: file location, intended slide, and image purpose.
- Output filename and directory.

If images are optional, say so in the outline. If images are required, define a stable asset directory such as `presentation_assets/images/` and keep image instructions outside final slide copy.

## 3. Requirements To Story

Convert requirements into audience-facing sections.

Example conversion:

| Requirement | Slide language |
| --- | --- |
| Explain problem context | "The project starts from a decision the audience recognizes." |
| Show method quality | "Raw inputs become reliable evidence." |
| Explain design choices | "The visual form matches the question being answered." |
| Show tool or product usability | "The workflow can be used, repeated, or inspected." |
| Present clearly | "The final arc goes from problem to evidence to value." |

Avoid visible phrases like `rubric coverage`, `score point`, or `评分点回扣`.

## 4. Claim Spine

Before building slides, write a claim spine:

- Slide number.
- Audience-facing claim title.
- Proof object: chart, metric card, image, architecture diagram, table, or flow.
- Key evidence: exact numbers, sources, files, or visible behavior.
- Omission notes: production instructions that should stay out of visible slide text.

Good title: `The onboarding flow loses users before the first value moment`.

Weak title: `Onboarding Analysis`.

## 5. Optional Asset Preparation

For optional images, screenshots, logos, or generated visuals:

- Use a dedicated asset directory.
- Name assets by intended use, not random timestamps.
- Keep large images out of Git unless the repository explicitly wants them tracked.
- Store capture or generation instructions in an asset plan document.
- Insert assets as separate movable objects, not as flattened slide backgrounds, unless explicitly approved.

If a local app or web page can be captured automatically, use browser automation. If assets must be prepared manually, create a clear capture list first.

## 6. Editable Build

Use a slide-generation source rather than hand-editing the PPTX for systemic work.

Recommended pattern:

- One slide module per slide.
- A shared helper file for colors, typography, metric cards, image blocks, and footer.
- Text, flows, metric cards, and diagrams as native editable objects.
- Optional images as separate image objects.
- Final PPTX exported from the generation source.

The deck should be easy to regenerate after copy, layout, or QA fixes.

## 7. Iteration Loop

Repeat until clean:

1. Export PPTX.
2. Render previews/contact sheet.
3. Inspect at thumbnail and full-size.
4. Run layout checks.
5. Scan slide text for banned meta language.
6. Inspect PPTX package for slide/media/text counts.
7. Fix the generation source and re-export.

Stop only when visual review and mechanical checks both pass.

## 8. Cleanup And Delivery

Keep final deliverables in the requested output directory.

Keep or delete scratch based on project preference, but do not place previews, layout JSON, generated modules, prompt files, or QA logs beside the final PPTX unless the user asks for them.

In the final response, mention:

- PPTX path.
- Major content/layout changes.
- Verification results.
- Any known residual gaps.
