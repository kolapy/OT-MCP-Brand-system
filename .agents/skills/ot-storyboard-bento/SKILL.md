---
name: ot-storyboard-bento
description: >-
  Default first step for new OpenText Bento video projects. Design and build simple,
  modular Bento-treatment video storyboards and B-roll guides in Figma using ONLY the
  exact components available in the Bento AE template (`Bento Base template (converted).aep`)
  and `OT_Corp_Brand_30fps.aep`, plus `ot-icons-library.onrender.com` SVGs and `@opentext`
  YouTube B-roll sourcing. Trigger by default whenever starting a new OpenText Bento video
  (unless the user explicitly asks to skip storyboarding) or when asked to storyboard/plan
  scenes, VO, and B-roll in Figma before animating in After Effects.
---

# OpenText Bento Storyboard System (`ot-storyboard-bento`)

**Default First Step**: Before building any new OpenText Bento video in After Effects (`ot-brand-motion`), always start here to produce a **simple, fast, 1:1 Figma storyboard** for user sign-off (unless the user explicitly says to skip storyboarding or already provides an approved storyboard).

## Core Guardrails (Non-Negotiable)
1. **Strictly Modular — NEVER Invent Off-Template Layouts**: Every storyboard frame MUST map **1:1** to an actual component in `Bento Base template (converted).aep` or `OT_Corp_Brand_30fps.aep` (listed below). Do **not** invent custom dashboards, bespoke UI collages, floating card clusters, or layouts that do not exist in the modular AE template.
2. **Build Simply in Figma**: Keep Figma construction lightweight and fast — clean flat frames, simple rounded-rectangle (`r = 18 px`) bays, real poster stills or clean `#E4ECFF` B-roll placeholders, `Inter` typography, and official SVGs. Avoid over-engineered auto-layout nesting, complex Figma component sets, or decorative fluff.
3. **Zero Orphan Words**: Never leave a single word stranded alone on its own line in any multi-line text block (headlines, body copy, pull-quotes, info pills, or lower thirds). Rebalance wraps to 2+ words per line and verify via `get_screenshot`.
4. **Name the Exact AE Component in Every Footer**: Every board's footer must state the exact AE comp name and theme (e.g., `Component: Split Copy - 2-Step Flow (Left) | BG: White`) so handoff to `ot-brand-motion` is 1:1 with zero guesswork.

## References & Bundled Brand Stills (Load on Demand)
- **Visual Asset Catalog (Figma)**: [OT-MCP-Brand-system](https://www.figma.com/design/jvKn3TaWvsC0U0NCpA7CGe) (`fileKey: jvKn3TaWvsC0U0NCpA7CGe`) — canonical visual contact sheet of all 74 real AE renders (`OT_Corp_Brand_30fps.aep` + `OT_Bento_30fps.aep`, `16:9` & `9:16`). Share with stakeholders or reference to ensure 1:1 fidelity with existing modules.
- [OT Icons Library Lookup](./references/ot-icons-library.md) — searching `/data/icons-index.json` (10,679 icons) and fetching/recoloring SVGs for Figma and AE.
- [9x16 Vertical Social Sub-Skill](../ot-brand-motion/references/social-9x16.md) — load **only** when storyboarding a `9x16` vertical social cutdown (social safe zones `220 px` top / `360 px` bottom / `140 px` right, Top/Bottom splits, no `L3`, `3-Up` even stacked rows).
- **Bundled Official Brand Stills (`./resources/`)** — ALWAYS upload these real renders into Figma via `upload_assets` (`scaleMode: "FILL"`). **NEVER** fake or redraw the OpenText logo with `Inter` text!
  - `resources/bumper_in_blue.png` — **Blue `ot` tile + white wordmark on Black** (`Bumper IN --BLUE` — **DEFAULT** for Bento & corporate videos so you never get a muddy blue-to-blue resolve into Living Blue)
  - `resources/bumper_in_white.png` — **White logo on Living Blue** (`Bumper IN --WHite` — use only with a valid reason, e.g., when transitioning into a non-Blue / White / full-bleed live-action opener)
  - `resources/bumper_in_black.png` — **Black logo on White** (`Bumper IN -- Black` — use only for light/clean/editorial themes with a valid reason)
  - `resources/sonic_ident_tile.png` — **Real Sonic Ident Part 1** (3D `ot` tile converge from `STD ident`)
  - `resources/sonic_ident_lockup.png` — **Real Sonic Ident Part 2** (final `ot opentext™` lockup from `STD ident`)

---

## Allowed Modular Template Catalog (1:1 AE Mapping)

Only use frames from this catalog — **nothing outside this list**:

### 1. Bookends (`OT_Corp_Brand_30fps.aep`)
- **Intro**: `Bumper IN` (**Default: `Blue` = Black BG** via `resources/bumper_in_blue.png` to avoid a blue-to-blue resolve into Living Blue; use `White` or `Black` only when there is a valid reason). *(Optional on standalone `9x16` social cutdowns; lead with a `1.5–2.0 s` hook instead.)*
- **Outro**: `STD ident` (Sonic Ident — upload `resources/sonic_ident_tile.png` and/or `resources/sonic_ident_lockup.png`).

### 2. Speaker Full-Screen & Theme Bridges (`Bento - MASTER`)
- **Speaker Full-Bleed**: Full `1920 × 1080` speaker frame (with optional `L3` lower third inside the white Bento `Border Frame` on `16x9` only — never `L3` on `9x16`).
- **Background Theme Swap (`HOLD` Bridge)**: Switching between **Living Blue BG** (`#00008B → #1A6AFF`, white text, white icon badges w/ royal-blue icons) and **White BG** (`#FFFFFF`, `#000000` primary / `#4A5568` secondary text, Living Blue gradient icon badges w/ white icons) ALWAYS happens via a **`HOLD` cut while the speaker is full-screen** — never fade/dissolve the background.

### 3. B-Roll Beats (`45 px` Even-Gap Grid, `r = 18 px` — `16x9`)
- **`Broll - 1-Up`**: `1` bay `(45, 45, 1830 × 990)` + optional `Info Pill - 1-Up` (`24 px` lower-left inset).
- **`Broll - 2-Up`**: `2` bays at `x = 45` & `x = 982.5` (`892.5 × 990` each) + optional `Info Pill - 2-Up (Left/Right)` (never straddle a pill across the center gutter).
- **`Broll - 3-Up`**: `3` bays at `x = 45, 670, 1295` (`580 × 990` each; in `9x16`: 3 evenly stacked rows) + optional `Info Pill - 3-Up`.
- **`Broll - 4-Up`**: `2×2` grid (`892.5 × 472.5` bays) at `(45, 45)`, `(982.5, 45)`, `(45, 562.5)`, `(982.5, 562.5)` + optional `Info Pill - 4-Up` (`24 px` lower-left bay insets).
- **`Broll - 50-50 Split (Copy Right)` / `(Copy Left)`**: One `892.5 × 990` B-roll bay + opposing open Living Blue or White canvas (`770 px` measure: `x = 1044..1814` Right / `x = 106..876` Left, optically centered on `y = 540`) with optional `96×96` Hero Icon Badge, `78–84 px` `Inter-Bold` headline, and `36 px` 3-line body copy (zero eyebrows or divider rules).

### 4. Split Text Slides (Speaker in One `892.5 × 990` Bay + Pure Oversized Type Opposite)
All 6 split comps support **Left** (`x = 106..876`) or **Right** (`x = 1044..1814`) in `16x9` (and **Top** `y = 555` / **Bottom** `y = 1278` centered on `x = 540` in `9x16`), on either **Living Blue BG** or **White BG**, with zero card boxes, zero eyebrows, and zero divider rules:
- **`Split Copy - Icon List (L/R)`**: `76 px` headline + 3 rows (`84×84` rounded icon badges + `54 px` titles / `28 px` sub-copy).
- **`Split Copy - Pull-Quote (L/R)`**: `360 px` `“` watermark (`15%` white on Blue BG / `15%` `#1A6AFF` on White BG) + `76 px` quote + 2-line attribution (`38 px` Bold / `28 px` Regular).
- **`Split Copy - 2-Step Flow (L/R)`**: 2 vertically connected steps (`84×84` icon badges + vertical connector line + `54 px` titles / `28 px` sub-copy).
- **`Split Copy - Icon Headline (L/R)`**: `96×96` Hero Icon Badge + `78–84 px` headline + concise body copy.
- **`Split Copy - Big Stat (L/R)`**: `184 px` hero KPI stat + concise label/sub-copy.
- **`Split Copy - Split Copy (L/R)`**: Pure oversized `78–84 px` headline + `36 px` 3-line body copy.

---

## Simple Figma Canvas Layout

- **3-column horizontal grid** of storyboard boards:
  - Board size: **`1920 × 1181`** (`1920 × 1080` visual frame + `101 px` footer below)
  - Column stride: **`2040 px`** (`x = 0, 2040, 4080` → `120 px` gap)
  - Row stride: **`1420 px`** (`y = 0, 1420, 2840, ...` → `239 px` gap)
- **Info Pill (`HUG`)**: White `#FFFFFF` pill (`r = 14–16 px`, soft shadow), `24 px` left/bottom inset inside its own bay, with left `44×44`–`48×48` `#1A6AFF` rounded icon badge (white SVG icon) + `Inter-Bold` `#0D1B3E` title + optional `Inter-Regular` `#4A5568` subtitle.
- **Physical Bento Transitions Only**: Note `Frame Up`, `Frame Down`, `Slide Left`/`Slide Right`, or `HOLD` BG swap — never opacity crossfades. Schedule `1-Up`, `4-Up`, or `50-50 Split` B-roll beats across single-camera speaker jump cuts.
- **Explaining Text Footer (`x = 0, y = 1098, w = 1920, h = 83`)**:
  1. **Header** (`Inter Bold`, 20 px, `#111827`): `FRAME XX | M:SS.s – M:SS.s | Scene Title`
  2. **VO** (`Inter Regular`, 16 px, `#374151`): `VO: "..."`
  3. **Component / B-Roll** (`Inter Regular`, 14 px, `#6B7280`): `Component: [Exact AE Comp Name] | BG: Blue/White | Visual: [B-roll clip + icon + transition]`

---

## Workflow

### Step 1: Beat Sheet (Mapped 1:1 to Modular Comps)
1. Break the script into timed beats (`3.5–5.5 s` per Bento beat, starting with `Bumper IN` and ending with `STD ident`).
2. Assign every beat an **exact comp from the Allowed Modular Template Catalog**, BG theme (`Blue` or `White`, swapping only on Full-Bleed Speaker `HOLD` bridges), VO line, B-roll concept, and icon keyword(s).

### Step 2: Source B-Roll (When Requested)
1. Query `https://www.youtube.com/@opentext/videos` with `yt-dlp --flat-playlist --print "%(id)s | %(duration_string)s | %(title)s"` (or use user-supplied footage).
2. Download only needed segments into `Assets/B-Roll/` (`30 fps`, `1920×1080`) and grab 1 clean PNG poster frame per clip (`ffmpeg -ss ... -frames:v 1`) for the Figma bays — or use clean labeled `#E4ECFF` placeholder bays if B-roll isn't sourced yet.

### Step 3: Fetch Official Icons from `ot-icons-library.onrender.com`
1. Follow [OT Icons Library Lookup](./references/ot-icons-library.md) to search `/data/icons-index.json` and fetch exact `.svg` markup.
2. Normalize stroke/fill color (`#FFFFFF` on blue badges, `#1A6AFF` on white badges) and insert via `figma.createNodeFromSvg(svgString)`.

### Step 4: Build Simply & Verify in Figma
1. Load Figma MCP's `figma-use` guidance (`skill://figma/figma-use/SKILL.md`) before calling `use_figma`.
2. Call `whoami` to get the user's `planKey`, then `create_new_file` (`editorType: "design"`) unless the user gave an existing `fileKey`.
3. Build the 3-column storyboard simply and cleanly via `use_figma` (`Inter` Regular / `Semi Bold` / `Bold`).
4. Call `get_screenshot` on the page and verify: 1:1 template accuracy, zero orphan words, clean contrast, icon sizing, and readable footers.
5. Share the Figma link + beat summary for user sign-off **before** moving to After Effects (`ot-brand-motion`).
