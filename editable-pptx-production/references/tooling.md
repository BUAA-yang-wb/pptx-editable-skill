# Tooling Notes

## Preferred Tool Stack

Use the Presentations plugin/artifact-tool workflow when available because it supports:

- Editable PowerPoint generation.
- Rendered slide previews.
- Layout JSON.
- Contact sheets.
- Package-level verification.

Typical helper scripts:

- `build_artifact_deck.mjs`: builds PPTX, previews, layout JSON, and contact sheet from slide modules.
- `render_artifact_slide.mjs`: renders individual slides during iteration.
- `check_layout_quality.mjs`: catches text overlap, overflow, cramped boxes, and layout issues.
- `cleanup_presentation_workspace.mjs`: removes scratch artifacts after final delivery.

Use `load_workspace_dependencies` to find bundled Node/Python paths when running document or presentation tooling in Codex Desktop.

## Editable Construction Pattern

Build slide content as native objects:

- Titles and bullets: editable text.
- Metric cards: rectangle shapes + editable text.
- Architecture/data flows: shape blocks + connectors/arrows.
- Charts: native chart objects when reliable, or editable primitives when simpler.
- Optional images/screenshots: separate image objects with captions, not flattened full slides.

Avoid:

- Markdown-to-PPT for final deliverables when editability matters.
- Whole-slide PNG exports.
- Online deck generators when account/export uncertainty is unacceptable.
- Using shrink-to-fit as a layout strategy.

## Artifact-Tool Build Shape

Common source layout:

```text
outputs/<thread-id>/presentations/<task-slug>/
  slides/
    common.mjs
    slide-01.mjs
    slide-02.mjs
  preview/
  layout/
  assets/
```

Common command shape:

```powershell
$env:HOME = "<user-home>"
$env:PYTHON = "<bundled-python>"
node "<presentations-skill>/scripts/build_artifact_deck.mjs" `
  --workspace "outputs/<thread-id>/presentations/<task-slug>/workspace" `
  --slides-dir "outputs/<thread-id>/presentations/<task-slug>/slides" `
  --out "<output-dir>/<deck-name>.pptx" `
  --preview-dir "outputs/<thread-id>/presentations/<task-slug>/preview" `
  --layout-dir "outputs/<thread-id>/presentations/<task-slug>/layout" `
  --contact-sheet "outputs/<thread-id>/presentations/<task-slug>/preview/contact-sheet.png" `
  --manifest "outputs/<thread-id>/presentations/<task-slug>/artifact-build-manifest.json" `
  --slide-count <n> `
  --slide-size 1280x720 `
  --scale 1
```

## Fallbacks

Use `pptxgenjs` only when artifact-tool/Presentations is unavailable or too heavy for the task. If using `pptxgenjs`, still preserve:

- Editable text and shapes.
- Separate image objects.
- Explicit dimensions and font sizes.
- Package checks after export.

If dependency resolution fails, check bundled Node module paths before downloading anything.

## Optional Image Or Screenshot Capture

If a deck needs images from a local app, web page, or document:

- Start the app/server or open the source document if needed.
- Use Playwright or browser automation when repeatable capture matters.
- Standardize viewport size and crop.
- Store large assets in a dedicated image directory such as `presentation_assets/images/`.
- Keep an image plan or capture guide for reproducibility.

Images are evidence or visual context assets. They are optional unless the outline or user explicitly requires them.
