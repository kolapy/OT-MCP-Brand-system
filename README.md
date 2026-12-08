# OpenText Motion Brand System

A modular, zero-plugin, 30 fps OpenText video production system for AI agents (After Effects, Figma, Premiere Pro, and Lightroom Classic) built on the **Agent Skills** open standard (`.agents/skills/` + `AGENTS.md`).

---

## Template Modules (`Projects/Modules/`)

- **Visual Asset Catalog (Figma)**: [OT-MCP-Brand-system](https://www.figma.com/design/jvKn3TaWvsC0U0NCpA7CGe) — full visual contact sheet of all 74 real AE renders across both modules (`16:9` & `9:16`).
- **`OT_Bento_30fps.aep`** — Dual-aspect (`16:9` + `9:16`) modular Bento video template with live `16x9 → 9x16` text sync (`24` linked comps), master-level `Speaker Reframe` (`Transform`) controls, `HOLD` Living Blue ↔ White auto-theming, `1/2/3/4-Up` + `50-50 Split` B-Roll beats, 6 pure-type Split Text Slides, parented Info Pills, native vector icons, and lightweight looped placeholders (`(Footage)/Placeholder_Footage/`).
- **`OT_Corp_Brand_30fps.aep`** — Canonical OpenText corporate brand package (`16:9` & `9:16`): `Bumper IN` (`White`, `Blue`, `Black`), `Lower Thirds (L3)`, `Transitions`, `Living Blue` / `Living Metal` backgrounds, and the official 2026 `Sonic Ident` (`STD ident`).

---

## Skill Modules (`.agents/skills/`)

- **`ot-storyboard-bento`** *(Default First Step)* — Simple, 1:1 modular Figma storyboarding locked strictly to the components in `OT_Bento_30fps.aep` and `OT_Corp_Brand_30fps.aep` (plus official `ot-icons-library.onrender.com` SVGs and `@opentext` B-roll sourcing).
- **`ot-brand-motion`** — After Effects motion assembly and animation at 30 fps (`ae-motion` MCP), including the on-demand **`references/social-9x16.md`** vertical social sub-skill (`Speaker Reframe` tracking, social safe zones, live text sync, no `L3`).
- **`interview-cut`** — Multi-camera interview cutting, acoustic sync, complementary audio ducking, Lumetri color continuity, jump-cut audits, and title/social QA (`premiere-pro-mcp` + `ae-motion`).
- **`photo-cull`** — Photo culling, grouping, IRE-calibrated color correction, and `OUTPUT/` export in Adobe Lightroom Classic (`lightroom` MCP).
- **`project-organization`** — Standardized two-bucket (`Assets/` + `OUTPUT/`) folder, bin, and naming layout across disk, Premiere Pro, and After Effects.
- **`project-recap`** — End-of-project cleanup audit and structured `RECAP.md` handoff generator.

---

## Quick Install

```bash
git clone https://github.com/kolapy/OT-MCP-Brand-system.git
cd OT-MCP-Brand-system
./setup.sh            # Symlink skills (pass --install-mcps to also install AE/Premiere/Lightroom MCPs)
```
