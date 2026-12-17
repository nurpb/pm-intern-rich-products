---
trigger: model_decision
description: >-
  Token and quota optimization playbook for Rich's Canva designs, POSM tripod
  banners and foam boards, image generation, visual previews, and Windows
  AVIF/PPTX/cutout asset processing.
---

# Canva POSM & Visual Asset Token Optimization

Apply these rules alongside `.agents/skills/richs-canva-posm-banner/SKILL.md` when creating or editing Rich's visual assets in Canva or preparing local media on Windows.

## 1. Skill-First Brand Reference
- Load `.agents/skills/richs-canva-posm-banner/SKILL.md` first for standard `4:5` (`1080 x 1350 px`) POSM coordinates, gradient stops, typography, and footer specs.
- Do **not** read all of `01-orientation/visual-identity-guidelines-2024.md` (`16.7 KB`) for routine POSM banners; inspect only the specific section needed via `Select-String` + `StartLine`/`EndLine` for non-POSM formats (presentations, brochures, icon usage, logo rules).

## 2. Minimal Canva MCP Round-Trips
- **Clone instead of rebuild:** Use `copy-design` from an approved master banner (e.g., Design 2 from Design 1, or a new SKU from an approved POSM template) to preserve `1080 x 1350` geometry, gradient band, and footer icons instead of reconstructing dozens of elements from scratch.
- **Batch `edit-design` operations:** Plan copy, exact coordinates, hex colors, and font sizes upfront before opening a transaction. Group element edits into minimal batches, followed by one consolidated `format_text` pass for newly added text — preventing single-element turns and transaction timeout re-reads.
- **Avoid redundant `read-design` dumps:** Reuse element IDs returned in the open transaction instead of repeatedly re-fetching full design JSON.

## 3. Vision Token & Asset Prep Discipline
- **Checkpoint-only visual reads:** Every `read_file` on a rendered PNG/JPG consumes heavy vision tokens. Inspect previews only at meaningful milestones (after a complete layout batch, after transparent cutout compositing on `#D31145`, and before requesting user approval for `finalize: "commit"`). Avoid extra thumbnail reads for minor text tweaks until batched.
- **One-shot `image-generator` briefs:** Specify exact framing, lighting, pure solid `#FFFFFF` background (for cutouts), no floor shadow, and zero stray text/badges on the first prompt to avoid costly regeneration loops.
- **Deterministic Windows asset prep:** Execute `.avif` -> `.png` decoding (`PresentationCore`), `.pptx` media extraction (`ZipFile`), cropping, and `#FFFFFF` flood-fill packshot cutouts (`LockBits`) in a single PowerShell/C# script rather than iterative AI or multi-turn shell loops.
- **Clean upload recovery:** Follow the skill's Canva upload workflow; if Canva returns `403`, immediately request a fresh `create-upload-url` instead of retrying an expired single-use upload token.
