---
name: interview-cut
description: >-
  Edit, sync, polish, and audit multi-camera studio or talk-show interviews and social cutdowns
  in Adobe Premiere Pro (`premiere-pro-mcp`) and After Effects (`ae-motion`). Use when the user
  asks to cut an interview, build social clips from a main edit, fix multi-cam audio sync or
  doubling/ducking, audit and eliminate jump cuts, match Lumetri color across camera angles,
  or polish intro titles and lower thirds (orphan prevention, clean naming, no L3s on social).
---

# Modular Multi-Cam Interview Cut (`interview-cut`)

A project-agnostic, modular workflow for editing, syncing, mixing, grading, and auditing multi-camera interviews and social cutdowns in **Premiere Pro** (`premiere-pro-mcp`) and **After Effects** (`ae-motion`).

This skill is intentionally **not tied to any single brand, client, or project**. Use only the module(s) you need for the current task (e.g., jump-cut audit only, audio ducking pass only, or end-to-end interview + social assembly).

## Modules (Load on Demand)
- [Multi-Cam Sync & Zero-Jump-Cut Editing](./references/multicam-sync-and-cutting.md) — per-segment acoustic cross-correlation (never assume one global reel offset), camera-switching rules, extending existing B-cam clips, and a frame-accurate jump-cut / 1-frame flash / gap audit script.
- [Audio Ducking & Dialogue Mix](./references/audio-ducking-and-mix.md) — complementary track ducking (`A1` vs. `A3`) to eliminate mic doubling/phase echo, music bed ducking, and protecting audio tracks during video-only batch placements.
- [Color Continuity & Graphics QA](./references/color-and-graphics-qa.md) — `Lumetri Color` matching across camera angles, zero-orphan typography rules, L3 naming/social-cut rules, sequential alpha rendering, and Premiere cache reload hygiene.

---

## Non-Negotiable Quality Standards

1. **Zero Jump Cuts (Always Switch Cameras or Cover with B-Roll)**:
   - Never leave a same-camera cut (`A → A` or `B → B`) exposed on a talking-head edit.
   - Every editorial cut on `V1` must switch cameras (`A → B` or `B → A`), or on single-camera interviews be cleanly covered by a B-roll cutaway, with zero 1-frame flashes and zero 1-frame gaps.
   - Prefer **extending an existing adjacent B-cam clip** (`trim_clip` with `duration`) over inserting a fresh clip—this automatically preserves its color grade, sync, and avoids disturbing audio tracks.
2. **Continuous V2-Over-V1 Waveform-Synced Assembly (Disable — Never Delete!)**:
   - **Never delete B-cam sections or place isolated, disconnected B-cam fragments on `V2`**. Instead, lay **Cam B continuously on `V2` directly on top of EVERY Cam A segment on `V1`** (including the opening shot!), synced precisely via audio waveform cross-correlation (keeping Cam A's master audio on `DIA1` and omitting duplicate Cam B audio unless needed for separate-mic ducking).
   - Once `V2` (Cam B) and `V1` (Cam A) are locked in waveform sync across the entire segment, **razor `V2` and DISABLE (`enable_disable_clip(..., enabled: false)`)** the spans where you want to show Cam A — **NEVER delete `V2` clips**. That way the editor can always re-enable (`Shift+E`) any B-cam angle later without ever losing sync or having to re-lay footage.
   - **Per-Segment Sync Check (Never Assume One Global Offset)**: Concatenated or multi-take camera reels frequently have mid-reel sync jumps (e.g., `+2.0s` / `60+` frames after a camera stop/start). Always measure acoustic cross-correlation **per edited segment** (and across multiple windows of the raw reel) before placing `V2`.
3. **Use the `OT MASTERS Template`, Submix Track Routing & `-3 dB` Hard Limiter**:
   - Always build new Premiere interview edits from **`OT MASTERS Template - 2026.prproj`** (or `OT MASTERS Template - Clean.prproj`) in `/Users/grjohns/Library/CloudStorage/OneDrive-OpenText/Animated Asset Library/_OT templates/OT MASTERS Template/` (sequence `MASTER Template`, 8-channel stem routing):
     - **`A1` (`DIA1`) & `A2` (`DIA2`)** → routed to **`DIA-Sub`** (Channels `3–4`, Dialog stems) + sent to `STERO MASTER` (`1–2`).
     - **`A3` (`MUS1`) & `A4` (`MUS2`)** → routed to **`MUS-Sub`** (Channels `5–6`, Music stems) + sent to `STERO MASTER` (`1–2`).
     - **`A5` (`SFX1`), `A6` (`SFX2`), `A7` (`SFX3`), `A8` (`BG`)** → routed to **`SFX-BG--SUB`** (Channels `7–8`, SFX/BG stems) + sent to `STERO MASTER` (`1–2`).
     - Place every audio asset strictly on its matching labeled track so 8-channel stem exports (`OT MASTERS - Export.epr`) and Vidyard stereo (`Ch 1–2`) work automatically.
   - **Master Mix Hard Limiter (`-3 dB`)**: Always apply a **Hard Limiter** in the **Audio Track Mixer** on the overall mix set to **`-3 dB`** (note: if Premiere's scripting API cannot insert track-mixer effects, flag it explicitly so the user adds Hard Limiter `-3 dB` on the master bus if not already baked into the template).
   - **Zero Audio Doubling & LUFS-Calibrated Dialogue-First Mix**:
     - When multiple camera tracks carry live mics (e.g., host on `DIA1`, guest on `DIA2`), never leave both tracks sitting flat at `0 dB`. Apply complementary speaker ducking (`+6 dB` active / `-18 dB` ducked, `0.2s` ramps) so only the active mic is hot at any moment.
     - Measure both dialogue and background music integrated loudness (`ffmpeg -vn -af ebur128`) before setting dB levels: gain-stage dialogue to **`-20` to `-18 LUFS`** (True Peak `<= -3.0 dBFS` with Hard Limiter) and duck music under active speech to **`-40` to `-44 LUFS`** (**`20–24 LU` below speech**). Never rely on a blind `-20/-22 dB` cut on hot `-9` to `-11 LUFS` stock music masters.
4. **Zero Ungraded Clips & B-Roll `~80 IRE` Continuity**:
   - Every newly inserted or replaced camera clip must immediately receive the exact matching `Lumetri Color` parameters of that camera angle.
   - Audit all live-action B-roll cutaways against the A-cam interview using Rec.709 luma scopes and RGB balance so peak highlights sit cleanly around **`80 IRE`** (`79–82 IRE`), midtones/shadows match A-cam density, and skin tones / white balance match A-cam without cool fluorescent casts.
5. **Zero Orphan Words & Balanced Title/Quote Hierarchy**:
   - Never leave a single word stranded alone on its own line in **any** multi-line text block (intro bumper, title card, split headline/body copy, pull-quote, info pill, or social caption).
   - Fix by either slightly reducing font size + leading (preserving `box_size` and 3D framing), adjusting container width, or inserting a balanced manual line break (minimum 2+ words per line). Visually inspect via `preview_frame` before rendering.
6. **Clean, Consistent Titles & Lower Thirds**:
   - Keep intro copy minimal and uniform across a series (no stray prefixes/suffixes unless explicitly requested).
   - Verify full speaker names, roles, and company names before rendering lower thirds—never leave first-name-only or company-only placeholders.
   - **No lower thirds (L3s) on social cuts**: Place L3s on the main full-length interview only; keep social cutdowns clean (Intro → Clip → Closer).
7. **Sequential Alpha Rendering & Premiere Cache Hygiene**:
   - Render `aerender` jobs **one at a time** on external/shared drives to avoid directory write-lock errors, using an alpha-capable output module (e.g., `High Quality with Alpha` / ProRes 4444).
   - When overwriting a `.mov` while Premiere Pro has it open, either version the filename (`_v2.mov`) or remind the user to `Make Offline → Link Media` / reopen the project so Premiere flushes stale file handles.

---

## Tooling Notes
- **Premiere MCP `readOnly` flag**: `verify_premiere_connection` may report `"readOnly": true` even when write tools (`trim_clip`, `add_to_timeline_batch`, `remove_from_timeline`, `apply_effect`, `add_audio_keyframes`, `save_project`) work normally. Do not assume edits are blocked without testing or asking the user.
- **Trimming timeline duration vs. source out**: In Premiere MCP, `trim_clip` with `outPoint` alone may update source out without extending timeline duration; pass `duration` when extending or shortening a clip's timeline footprint, and always verify `after.start`, `after.end`, and `after.duration` in the response.
- **Essential Sound (`Enhance Speech`) & AE Dynamic Link**: Premiere's ExtendScript API cannot add Essential Sound's AI `Enhance Speech` module programmatically—note clearly if rebuilt clips need it re-enabled. Additionally, when importing a Premiere `.prproj` sequence with `Enhance Speech` into After Effects via Dynamic Link, AE's audio bridge frequently drops to `0.000` silence after a few seconds; always export a lossless 48 kHz WAV dialogue stem from Premiere (`Waveform Audio 48kHz 16-bit.epr` to a colon-free path), import it synced in AE, and mute the Dynamic Link layer's audio.
- **AME Burn-In Captions Preset Verification**: In Premiere/AME `.epr` presets, `ADBECaptionExportOption = 1` creates an external `.srt` sidecar file, whereas **`ADBECaptionExportOption = 2`** burns captions into the video. Always verify the `.epr` value and spot-check a rendered frame with `ffmpeg` before batch-exporting a series.
- **Avoid Heavy Local Video Transcoding**: Restrict `ffmpeg` to lightweight audio-only (`-vn`) extraction/LUFS measurement and single-frame PNG grabs—never batch-transcode heavy 4K/RAW camera files locally when Premiere/AE can conform frame rates natively.

---

## Mandatory Post-Edit QA Audit (Run Before Finishing)

Before reporting any interview edit or fix as complete, verify all 5 gates:
1. **Jump-Cut & Gap Sweep**: Run the boundary audit script from [Multi-Cam Sync & Zero-Jump-Cut Editing](./references/multicam-sync-and-cutting.md) — confirm every `V1` edit point switches cameras (`A ↔ B`) with `0` exposed jump cuts, `0` 1-frame flashes, and `0` gaps.
2. **Per-Segment Sync Check**: Confirm every edited segment's B-cam video and audio match the measured acoustic offset for that segment's source range.
3. **Audio Track, Locking & Ducking Check**: **ALWAYS lock existing audio tracks (`lock_track`) BEFORE running `add_to_timeline_batch` with `linkAudio: false`** (otherwise Premiere temporarily drops linked audio onto the matching audio track in overwrite mode before deleting it, wiping music beds or dialogue underneath!). Confirm `DIA1`/`DIA2` and `MUS1`/`MUS2` have all expected clips intact, complementary ducking keyframes are present with no flat `0 dB` overlaps, and the music bed ducks cleanly under dialogue.
4. **4K-on-1080p Scale / Framing & Color Continuity Check**: Whenever placing high-resolution footage (e.g., 4K `3840×2160` or 4K DCI `4096×2160`) onto a `1080p` (`1920×1080`) sequence, **immediately verify and set `Motion → Scale`** (e.g., `50%` via `set_clip_properties_batch`) so clips are never left zoomed in at `100%`, and confirm every `V1` and `V2` clip—especially any newly inserted clip—carries the matching `Lumetri Color` grade for its camera angle.
5. **Graphics & Social Compliance Check**: Visually verify every modified title/L3 frame (zero orphan words, verified full names/titles), and confirm social cutdowns contain **zero L3s**.
6. **Save Project**: Call `save_project` in Premiere Pro / After Effects only after all checks pass.
