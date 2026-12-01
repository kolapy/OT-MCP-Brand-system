# Color Correction (IRE) & Organized Export

> Requires `"LIGHTROOM_MCP_TOOLSETS": "all"` (or `"develop"`) in `mcp_config.json`.

## 1. Measure Baseline WB & Skin IRE
Pick **1 clean representative keep** per person or lighting setup.
1. Call `get_photo_metadata` with `sections: ["developSettings"]` on the reps to confirm whether any edits already exist.
2. Measure baseline values from the rep preview JPEGs using Python + NumPy/Pillow:
   - **Background / neutral reference**: sample top-left + top-right corners (for seamless/studio) to check RGB balance (neutral = `R ≈ G ≈ B` within `±2`) and background IRE (`Rec.709 luma / 255 * 100`).
   - **Skin / face region**: sample upper-center face ROI using a broad skin heuristic (`R > G > B`, `R - B > 12`, excluding near-white backdrop and black hair) and compute `p50` (midtone), `p90` (lit cheek/forehead), and `p98` (specular peak) in IRE.

```python
def rec709_luma(rgb):
    return 0.2126 * rgb[..., 0] + 0.7152 * rgb[..., 1] + 0.0722 * rgb[..., 2]
```

## 2. Calibrate Natural-Match Grade on Representatives
Apply per-rep adjustments via `set_develop_settings` (SDK keys: `Exposure2012`, `Contrast2012`, `Highlights2012`, `Shadows2012`, `Whites2012`, `Blacks2012`, `Texture`, `Vibrance`, `LuminanceAdjustmentOrange`, `SaturationAdjustmentRed`, plus `Temperature`/`Tint` only if WB is off):

- **White studio seamless target**: neutral RGB, backdrop `95–99 IRE`.
- **Natural-match skin tone targets**:
  - Skin specular highlights (`p98`) capped `<= 80 IRE` (avoid hot forehead/nose clipping).
  - Lit skin (`p90`) `~70–76 IRE`.
  - Natural midtones (`p50`) preserved per skin tone (fair `~55–68 IRE`, medium `~45–58 IRE`, deep `~42–52 IRE`).
- **Typical clean studio headshot baseline**:
  - `Contrast2012`: `+6` to `+8`
  - `Highlights2012`: `-12` to `-28` (protects forehead/cheek speculars)
  - `Shadows2012`: `+18` to `+32` (lifts dark hair/wardrobe/deep skin cleanly)
  - `Whites2012`: `+5` to `+25` (cleans studio white backdrop without lifting skin)
  - `Blacks2012`: `-6` to `-8` (anchors contrast)
  - `Texture`: `-5` (subtle flattering skin polish)
  - `Vibrance`: `+6` to `+8`
  - `LuminanceAdjustmentOrange`: `+6` to `+8` (cleanly lifts skin luminance)
  - `SaturationAdjustmentRed`: `-4` to `-6` (optional, only if subject has rosy/reddish cast)

## 3. Visual & Numeric Verification Loop
1. Fetch updated previews of the reps via `get_photo_previews` (`size: 512`).
2. Re-measure backdrop + skin IRE in Python and build a single side-by-side contact sheet (`graded_reps.jpg`) to inspect all reps together for visual continuity.
3. Nudge any rep whose specular peak exceeds `~80–81 IRE` or looks mismatched before fanning out.

## 4. Fan Out to All Non-Rejected Photos
Use `copy_develop_settings` from each calibrated rep (`source_id`) to all remaining non-rejected photo IDs (`target_ids`) in that person/lighting cluster, explicitly passing the `settings` whitelist so no unintended crop/mask/metadata is copied. Leave rejected (`X`) photos ungraded unless requested.

## 5. Sequential Organized Export (`OUTPUT/`)
- **CRITICAL**: Lightroom Classic runs **one `export_photos` job at a time**. Always export one folder/group sequentially and wait for `complete: true` before starting the next.
- Destination convention (aligned with `project-organization`):
  `<Project Root>/OUTPUT/<Shoot Folder>/<Group Name>/`
  (e.g., `OUTPUT/Headshots/01 - Jane Doe/`).
- Default delivery settings (override if user specifies web dimensions or TIFF):
  - `format: "jpeg"`, `quality: 95`, `on_existing: "overwrite"` (full resolution).
- After all folders finish, verify file counts on disk match expected non-rejected counts (`0` skipped, `0` missing).
