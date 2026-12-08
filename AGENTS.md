# OpenText Motion Brand System — Agent Instructions

This repository provides modular **OpenText motion graphics templates** (After Effects, 30 fps, zero third-party plugins) and **Bento storyboard assets** (Figma) for AI coding/creative agents.
- **Visual Asset Catalog (Figma)**: [OT-MCP-Brand-system](https://www.figma.com/design/jvKn3TaWvsC0U0NCpA7CGe) (`fileKey: jvKn3TaWvsC0U0NCpA7CGe`) — visual contact sheet of all 74 real AE renders (`OT_Corp_Brand_30fps.aep` + `OT_Bento_30fps.aep`, `16:9` & `9:16`). Keep it updated in the same raw contact-sheet style whenever new template modules are added.

## Available Skills (Agent Skills Open Standard)
Load the relevant skill from `.agents/skills/` before editing Figma or After Effects:
- **After Effects Production**: [`.agents/skills/ot-brand-motion/SKILL.md`](./.agents/skills/ot-brand-motion/SKILL.md) — uses `ae-motion` MCP with `Projects/Modules/OT_Corp_Brand_30fps.aep`, `Projects/Modules/OT_Bento_30fps.aep`, and `Projects/AE MCP Brand System.aep`.
- **Figma Bento Storyboarding**: [`.agents/skills/ot-storyboard-bento/SKILL.md`](./.agents/skills/ot-storyboard-bento/SKILL.md) — uses `figma` MCP, `ot-icons-library.onrender.com`, `@opentext` B-roll sourcing, and bundled official brand stills in `.agents/skills/ot-storyboard-bento/resources/`.
- **Multi-Cam Interview Cut & QA**: [`.agents/skills/interview-cut/SKILL.md`](./.agents/skills/interview-cut/SKILL.md) — project-agnostic multi-cam editing, per-segment acoustic sync, complementary audio ducking, Lumetri color continuity, zero-jump-cut audits, and orphan-free title / social-cut QA (`premiere-pro-mcp` + `ae-motion`).
- **Photo Culling, Organization & Grading (Lightroom Classic ONLY)**: [`.agents/skills/photo-cull/SKILL.md`](./.agents/skills/photo-cull/SKILL.md) — shoot-agnostic photo culling, contact-sheet visual review, per-person/scene collections, IRE-calibrated natural color correction, and sequential `OUTPUT/` export via `lightroom` MCP (`@mskalski/lightroom-mcp`). Works with **Adobe Lightroom Classic only** (not Lightroom CC/Cloud).
- **Project Organization Standard (Always Reference)**: [`.agents/skills/project-organization/SKILL.md`](./.agents/skills/project-organization/SKILL.md) — standardized two-bucket (`Assets` + `OUTPUT`) folder, bin, and naming layout across disk storage, Premiere Pro (`.prproj`), and After Effects (`.aep`).
- **Project Closeout, Cleanup & Recap**: [`.agents/skills/project-recap/SKILL.md`](./.agents/skills/project-recap/SKILL.md) — end-of-project/session audit and safe cleanup across disk, Premiere, and AE (enforcing `project-organization`), plus a structured `RECAP.md` at project root capturing deliverables, specs, gotchas, and next steps.

## Non-Negotiable Rules
1. **30 fps everywhere** (`1920x1080` 16:9, `1080x1920` 9:16, `3840x2160` 4K).
2. **Never redraw or fake the OpenText logo** — use the real bundled brand stills in Figma and the real `Bumper IN` (White/Blue/Black) and `STD ident` (Sonic Ident) comps in After Effects.
3. **Never edit canonical templates in place** — import the needed module `.aep` into `_OT_Brand_Dependencies/` or `save_project` to a new file first.
4. **Zero third-party AE plugins** — use `Inter` typography and native AE expressions only.
5. **Zero orphan words in any text block** — never leave a single word stranded alone on its own line in any headline, body copy, pull-quote, title card, CTA bumper, lower third, info pill, or Figma storyboard frame. Balance wraps (minimum 2+ words per line on multi-line blocks) via manual line breaks, container width, or slight font-size/leading adjustments, and verify visually before finishing.
6. **Figma Storyboard First for New Bento Projects** — when starting a new OpenText Bento video project (unless the user explicitly asks to skip storyboarding or provides an approved storyboard), always run [`ot-storyboard-bento`](./.agents/skills/ot-storyboard-bento/SKILL.md) first to build a simple, 1:1 modular Figma storyboard using **only** existing template components, and get user sign-off before assembling in After Effects.
