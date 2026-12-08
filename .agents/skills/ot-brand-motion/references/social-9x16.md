# OpenText 9x16 Vertical Social Sub-Skill (`social-9x16`)

Load this reference whenever building, adapting, or auditing **`9x16` vertical social** videos (`1080×1920`, `30 fps`) in `Bento Base template (converted).aep` (`OUTPUT/OUTPUT - 9x16/Bento - MASTER (9x16)`) or net-new social cutdowns for LinkedIn, Instagram Reels, YouTube Shorts, and TikTok.

---

## 1. Master-Level `Speaker Reframe` Rule (Never Edit Source Holders)

Keeping the speaker dead-centered in frame on vertical video is the #1 visual quality requirement — and **all reframing MUST live at the master comp level**, never baked into the source precomps:

1. **Keep Both Source Holders Strictly Neutral**:
   - `Footage Holder - Primary` (`16x9`, `1920×1080`): `Position [960, 540]`, `Scale [100, 100]`
   - `Footage Holder - Primary (9x16)` (`1920×1920` square): `Position [960, 960]`, `Scale [178, 178]` (neutral height-fill of `1920 / 1080 = 177.8%`)
   - **Never pan or crop inside the source holders** — baking offsets into the source holder breaks multi-shot cuts and makes `16x9` and `9x16` fight each other.
2. **Always Use the `Speaker Reframe` (`Transform` / `ADBE Geometry2`) Effect on the Master Layer**:
   - Both `Bento - MASTER - 16x9` (`Footage Holder - Primary`) and `Bento - MASTER (9x16)` (`Footage Holder - Primary (9x16)`) carry a native **`Speaker Reframe`** (`ADBE Geometry2`) effect.
   - Because the layer's own `Transform` (`Position`/`Scale`) is driven by `MATTE` parenting and animated split keyframes, `Speaker Reframe` gives you full, independent pan/zoom control without ever disturbing `MATTE` animation.
3. **Keep the Speaker Always in Frame Across Every Cut & Movement**:
   - **Center horizontally on `x = 540`** (nose/eye-line dead-center, symmetric ear clearance) with clean, consistent portrait headroom across both full-bleed (`1080×1920`) and Top/Bottom splits (`1008×890`).
   - **Hard cuts / multi-angle edits**: Keyframe `Speaker Reframe → Position` (and `Scale` if switching wide ↔ tight) using **`HOLD` keyframes on the exact cut frame** so framing snaps cleanly on the cut with zero drift.
   - **Off-center, walking, or stage/PiP speakers**: Track the speaker with smooth eased `Speaker Reframe → Position` keyframes so they never drift toward the frame edge or disappear during a split.
   - **Two-person / wide shots**: Punch in with `Speaker Reframe → Scale` and pan to the active speaker on each cut (`HOLD` keyframes) — never leave an active speaker half-cropped at the side edge.
   - **Zero black-edge overscan check**: Whenever panning `Speaker Reframe → Position`, confirm `Scale` provides enough overscan margin so zero black gaps appear at any edge of the full-bleed `1080×1920` frame or `1008×890` split window.
4. **Why `Footage Holder - Primary (9x16)` Is `1920×1920` (Square)**:
   - When `Bento - MASTER (9x16)` scales the speaker down to `60%` for Top/Bottom splits, a `1080×1920` precomp would shrink to `648 px` wide (narrower than the `1008 px` Bento bay, causing side pillars).
   - At `1920×1920` (`Anchor [960, 960]`), `60%` scale still spans `1152 px > 1008 px`, filling the rounded bay edge-to-edge cleanly.

---

## 2. Canvas, Grid & Platform Social Safe Zones

- **Format**: `1080×1920`, `30 fps`, **`36 px` uniform outer margin and card gap** (inner Bento content width = `1008 px`, `x = 36..1044`).
- **Platform UI Safe Zones** (Reels, Shorts, TikTok, LinkedIn Vertical):
  - **Top Safe Zone (`0–220 px`)**: Reserved for platform headers, story progress bars, and search chrome. Never place headlines, stat numbers, or critical text above `y = 220`.
  - **Bottom Safe Zone (`1560–1920 px`, bottom `360 px`)**: Reserved for captions/subtitles, account handle, post copy, and audio ticker. Never place split text, stat callouts, or Info Pills below `y = 1560`.
  - **Right Action Rail (`940–1080 px`, right `140 px`)**: Reserved for Like / Comment / Share / Bookmark icons. Keep primary text optically centered on `x = 540` with generous side margins (`>= 72–96 px`), and never anchor CTAs or badges in the bottom-right rail.
- **No Broadcast Lower Thirds (`L3`) on Social**:
  - Do **not** place standard `L3` lower thirds on `9x16` social cutdowns — platform captions and bottom UI chrome collide with them. Introduce speakers via opening context, kinetic title copy, or the social post caption instead.

---

## 3. Live `16x9` → `9x16` Text Sync & Override Control

- **Single-Source Editing**: All **24 `9x16` text-bearing comps** (`12` Split Text Slides, `2` 50-50 B-Roll Splits, `10` Info Pills) dynamically inherit copy from their matching `16x9` comps via `style.setText(...)`.
  - Editing copy in `16x9` updates `9x16` automatically while preserving `9x16`'s larger font sizes, leading, tracking, and centered layout.
- **When to Uncheck `Sync Text from 16x9`**:
  - Every `9x16` comp has a **`Sync Text from 16x9`** checkbox (default **ON**) on its `Theme & Position CTRL` or `Info Pill CTRL` layer.
  - Uncheck it and tighten the `9x16` text directly whenever synced `16x9` copy:
    - Creates a **single-word orphan** on its own line (Rule #5: Zero Orphan Words),
    - Wraps past `3` lines in a split band or looks cramped on mobile, or
    - Pushes an auto-sizing `Info Pill` wider than `~936 px` (must stay comfortably inside the `1008 px` bay width).

---

## 4. `9x16` Bento Geometry & Optical Centering

- **Top / Bottom Split Alternation** (replaces `16x9` Left/Right):
  - Speaker bay (`1008×890`, `18 px` corner radius) alternates between **Top (`y = 481`)** and **Bottom (`y = 1439`)**.
  - Split Text Slides occupy the opposing social-safe band:
    - **Top Text Band**: optically centered on **`y = 555`** (clear of top `220 px` UI).
    - **Bottom Text Band**: optically centered on **`y = 1278`** (clear of bottom `360 px` UI).
  - All `9x16` Split Text Slides are scaled **`126–132%`** and **optically centered on `x = 540`** — never left-pinned to a `16x9` column edge.
- **B-Roll Beats (`Assets/Components/9x16/B-Roll Beats/`)**:
  - `1-Up`: `1008×1848` full-height Bento card (`36 px` margin all around).
  - `2-Up`: Two stacked `1008×906` bays (`36 px` gap).
  - `3-Up`: **Three evenly stacked `1008×592` rows** (`36 px` gaps) — never a cramped 2+1 split.
  - `4-Up`: `2×2` grid (`486×906` bays, `36 px` gaps).
  - `50-50 Split (Copy Top / Copy Bottom)`: `1008×890` B-roll bay + optically centered oversized `Inter` copy + toggleable shadow-free `96×96` Hero Icon Badge in the opposing safe band.
- **Social-Safe Info Pills (`Assets/Components/9x16/Info Pills/`)**:
  - Bottom-bay pills and `1-Up` pills are **lifted to `y = 1560`** (`360 px` clear of the bottom platform UI) rather than pinned to the physical bottom of the card (`y = 1860`).
  - Keep `Motion Blur ON`, parent directly to `Bay N - Matte`, start `1` frame after bay landing, and verify `sourceRectAtTime()` auto-width stays well inside `1008 px`.

---

## 5. Social Pacing, Hooks & Motion Parity

- **Hook in the First `1.5–2.0 s`**:
  - For standalone social cutdowns (`15–60 s`), lead immediately with the speaker's strongest line or a punchy visual hook. Skip long `7.8 s` broadcast `Bumper IN CTA` intros on social unless explicitly requested; close cleanly with the `9x16` `STD ident`.
- **Sound-Off Scannability**:
  - Social feeds autoplay muted. Keep split headlines concise (`<= 4–6 words`), body copy scannable (`<= 2–3 lines`), zero orphan words on any line, and leave the bottom `360 px` clean for burned-in or platform captions.
- **Exact Motion DNA Parity with `16x9`**:
  - Use the same **`6-frame` (`0.20 s`) organic overlap** on Frame In/Out (`Orange` keyframe label `11`), **`61 / 60` easing** on all `MATTE` + `Primary Scale` transitions (`Green` label `9` for Full-Bleed ↔ Split), and **`HOLD` keyframes** (`Default` label `0`) for off-screen resets and Blue ↔ White background swaps while the speaker is full-frame.
  - Keep `BG - NEW Lving Blue (9x16)` `White BG Blend (%)` keyed with **`HOLD` keyframes** during full-frame speaker bridges (never dissolve/fade between Blue and White backgrounds).

---

## 6. Mandatory `9x16` Visual QA Checklist

Before saving or rendering `Bento - MASTER (9x16)`, render a multi-timestamp `preview_frame` contact sheet covering full-bleed speaker, every Top/Bottom split, B-roll beats + Info Pills, Blue & White BG acts, and every speaker camera cut, and verify:

1. **Speaker Always Centered in Frame**: Nose/eye-line centered on `x = 540`, clean headroom, zero cropped ears/chins, and zero black edges on every full-bleed frame, split bay, and camera cut — controlled strictly via `Speaker Reframe` on `Footage Holder - Primary (9x16)`.
2. **Source Holders Untouched**: `Footage Holder - Primary (9x16)` remains neutral (`Position [960, 960]`, `Scale [178, 178]`).
3. **Social Safe Zones Respected**: All split text, stat callouts, and Info Pills stay within `y = 220..1560`, clear of the top `220 px`, bottom `360 px`, and right `140 px` platform UI zones, with zero broadcast `L3` overlays.
4. **Synced Text & Auto-Theme Clean**: Zero orphan words, zero pill overflow past `1008 px`, crisp White-on-Blue and Black-on-White auto-theme contrast, and `0` expression errors.
