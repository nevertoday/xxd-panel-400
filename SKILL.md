---
name: xxd-panel-400
description: "XXD Panel 400｜Carved Type Grid: keeps the photograph in the upper half and turns its central object or place into a hard-edged, single-colour silhouette in the lower half, set on warm grey-white. A huge vertical title runs down one column with knife-cut breaks in its strokes; thin hand-ruled frames divide the page into dense, orderly cells, while a large index balances the opposite corner and small vertical captions sit beside the subject. The spot colour follows the strongest hue in the photograph, held vivid against the pale ground. Text may be in any language; Chinese, when used, is in simplified characters, with small English as accompaniment. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-400 or asks for a carved vertical title, single-colour silhouette, ruled exhibition grid or New-Chinese Swiss editorial poster from a photo."
---

# XXD Panel 400

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

Keep the upper half as the original photograph, then make the lower half a warm grey-white exhibition type field. Identify the photo’s central object or place and reduce it to a hard-edged silhouette that sits within one grid cell; the title names that concrete subject and becomes the main image. Use one flat spot colour taken from the photograph’s strongest hue, at a vivid mid value against the pale ground. Set the heavy title vertically through a full column, with knife-cut gaps in its strokes, and use thin hand-ruled frame lines to divide the field edge to edge into dense but orderly sections. Let the giant title hold the weight on one side and place a large index in the opposite corner as a counterweight. Fill the remaining cells with vertical captions, restarted numbering, and small English accompanying the main text; keep the lettering exhibition-like and factual, without reflective musings. Text may be in any language; when Chinese appears, use simplified characters. Keep the photo above photographic and let the lower design carry the single-colour silhouette and structured type. Reject multicolour fills, soft or rounded subject rendering, loose unruled layouts, horizontal display titles, decorative illustration in place of the silhouette, reflective copy, and new text over the photograph.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-400/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-400-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
