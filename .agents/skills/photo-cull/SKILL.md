---
name: photo-cull
description: >-
  Cull, group, color-correct, and export any photo shoot (headshots, events, portraits, product,
  editorial, B-roll stills) in Adobe Lightroom Classic using the `lightroom` MCP server
  (`@mskalski/lightroom-mcp`). Requires Adobe Lightroom Classic only (does NOT work with
  Lightroom CC/Cloud). Use when the user asks to cull blurry or bad photos, group a shoot by
  person/scene/setup into collections, run IRE-calibrated color correction, or batch-export
  organized JPEGs/TIFFs into a project's OUTPUT folder.
---

# Shoot-Agnostic Photo Culling, Organization & Grading (`photo-cull`)

A modular, non-destructive workflow for culling, organizing, color-correcting, and exporting any photo shoot in **Adobe Lightroom Classic** via the `lightroom` MCP server ([`Automaat/lightroom-mcp`](https://github.com/Automaat/lightroom-mcp)).

> [!IMPORTANT]
> **Adobe Lightroom Classic ONLY.** This skill and the `lightroom` MCP server work **exclusively with Adobe Lightroom Classic** (desktop catalog + Lua plug-in). They do **not** work with Adobe Lightroom (Cloud / CC), Lightroom Web, or Lightroom Mobile.

---

## Prerequisites & MCP Setup Check

1. **MCP Server**: `@mskalski/lightroom-mcp` registered as `"lightroom"` in `mcp_config.json`.
   - For culling & collections only: default `core` toolset is sufficient.
   - For color correction / Develop edits: `"env": { "LIGHTROOM_MCP_TOOLSETS": "all" }` (or `"develop"`) **must** be set and the MCP client refreshed.
2. **Lightroom Classic Plug-in**:
   - Install once: `npx -y @mskalski/lightroom-mcp install-plugin` (copies `LightroomMCP.lrplugin` to `~/Library/Application Support/Adobe/Lightroom/Modules/` on macOS or `%APPDATA%\Adobe\Lightroom\Modules\` on Windows).
   - **Fully quit and reopen Lightroom Classic** (`Cmd+Q` / `Alt+F4` — *Reload Plug-in* alone is not enough on first install).
   - In Lightroom Classic: **File → Plug-in Manager → Lightroom MCP → Start Server** (must show *"Server running"*).
   - *macOS caveat*: Lightroom Classic only initializes the plug-in once its window has been brought to the foreground at least once.
3. **Quick Connection Test**: Call `list_collections` (`limit: 10`) or `get_selected_photos` (`limit: 10`) before starting work.

---

## Modules (Load on Demand)

- [Culling, Clustering & Contact Sheets](./references/culling-and-contact-sheets.md) — folder discovery, filename/timestamp sorting, automatic session/person/scene clustering, parallel `get_photo_stats` + `get_photo_previews` batching, Pillow labeled contact-sheet generation, sharpness-vs-framing gotchas, and non-destructive flagging/collections.
- [Color Correction (IRE) & Organized Export](./references/color-ire-and-export.md) — measuring baseline white balance and Rec.709 skin/highlight IRE on representative frames, natural-match vs. strict IRE grading across diverse skin tones, `copy_develop_settings` fan-out, and sequential `export_photos` into `OUTPUT/`.

---

## Non-Negotiable Rules

1. **100% Non-Destructive Culling**:
   - **Never** delete photos from disk or call `remove_photos_from_catalog` unless the user explicitly asks.
   - Mark clear failures with `set_rating_and_flag` (`flag: "reject"`).
   - Mark uncertain, candid, or playful shots with `set_color_label` (`label: "yellow"`, *"needs a look"*) — preserve existing labels unless approved.
   - Store cull reasons in Lightroom's private AI metadata (`set_ai_metadata` `reason` field), **never** as public keywords or captions.
2. **Always Visually Inspect — Never Cull by Stats Alone**:
   - Whole-frame Laplacian `sharpness` from `get_photo_stats` drops dramatically on wide/landscape shots with clean backgrounds (e.g., white studio seamless) compared to tight/portrait crops.
   - Always build labeled Pillow contact sheets from `get_photo_previews` and visually verify eyes, focus, expression, motion blur, flash misfires, and framing before rejecting.
3. **Never Guess Unverified Subject Names**:
   - Check project support docs, call sheets, or filenames first to map clusters to names.
   - If a person or scene cannot be confirmed with 100% certainty, use a clear descriptive placeholder (e.g., `06 - Unconfirmed (Blue Sweater)`) and ask the user to confirm before finalizing names.
4. **Natural-Match Exposure & Skin Tone IRE**:
   - When asked for `80 IRE` skin tones across subjects with diverse skin tones, default to **Natural Match** (confirm with user if ambiguous): neutral white balance, skin specular highlights capped `<= 80 IRE`, and natural midtones per skin tone (fair `~65–75 IRE`, medium `~55–65 IRE`, deep `~45–55 IRE`). Pushing deep skin to `80 IRE` overexposes the subject and clips backgrounds.
   - Always calibrate on **1 representative keep per cluster/lighting setup**, verify updated previews + IRE numbers, then fan out via `copy_develop_settings`.
5. **Sequential Exports Only (`OUTPUT/` Standard)**:
   - Lightroom Classic runs **one `export_photos` job at a time** — never fire parallel `export_photos` calls.
   - Export non-rejected keeps into organized subfolders under the project's `OUTPUT/` directory (e.g., `OUTPUT/<Shoot Name>/<Group>/`), following [`project-organization`](../project-organization/SKILL.md).

---

## Mandatory Post-Work QA Checklist

Before reporting a shoot as complete, verify:
1. **Collection Counts**: `list_collections` confirms every cluster collection exists and its photo counts sum to the exact folder total.
2. **Cull Accounting**: Clean Keeps + Rejected (`X`) + Yellow = Total photos inspected, with `0` missing IDs.
3. **Grade Consistency (if graded)**: Representative previews visually verified side-by-side and measured IRE within target (`<= 80 IRE` skin highlights, no unintentional clipping); rejects left ungraded unless requested.
4. **Export Verification (if exported)**: Count files on disk in every `OUTPUT/` subfolder and confirm `0` skipped and `0` missing.
