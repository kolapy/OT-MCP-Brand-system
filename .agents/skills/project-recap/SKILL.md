---
name: project-recap
description: >-
  End-of-project and end-of-session closeout skill that audits and cleans up disk folders,
  Adobe Premiere Pro (.prproj) bins, and Adobe After Effects (.aep) folders according to
  `project-organization` standards, then writes or updates a structured `RECAP.md` at the
  project root detailing what was done, deliverable status, technical specs, and exact next
  steps. Auto-trigger whenever the user says they are wrapping up, ending, pausing, closing
  out, or archiving a project (e.g., "wrap up", "recap", "we're done", "close out project",
  "clean up and leave a recap", "hand off"), or after final deliverables are exported.
---

# Project Closeout, Cleanup & Recap (`project-recap`)

Run this skill whenever ending a session, pausing a project, or delivering finals so every project is left spotless on disk and inside Adobe apps—and any human or AI picking it up later knows **exact status, specs, and next steps in 10 seconds**.

Always pair with **`project-organization`** (`Assets/` + `OUTPUT/` two-bucket standard).

---

## Core Safety Rules (Non-Negotiable)

1. **Never Silently Delete Originals or Deliverables**: Never delete raw camera footage, `.prproj`, `.aep`, approved `OUTPUT/` exports, or support docs without explicit user confirmation.
2. **Never Break Active Adobe Links**: Before moving or renaming any file on disk (`Assets/`), check whether an open Premiere `.prproj` or After Effects `.aep` references that path. If it is actively linked, either relink it cleanly inside the app (`relink_media` / `footageItem.replace()`) or leave it in place and document it in `RECAP.md`.
3. **Archive Before Deleting Ambiguous Files**: For superseded rough renders (e.g., `Rough 1` after `Rough 2`/`Final` exists) or old versioned stems, either ask the user first or move them into `OUTPUT/_Old_Roughs/` / `Assets/_Archive/` rather than hard-deleting.
4. **Preserve Prior Recap History**: If `RECAP.md` already exists at the project root, update the current status/deliverables in place and append a dated entry under **Session Log**—never wipe prior context.

---

## Closeout Workflow (Run in Order)

### Phase 1: Disk Audit & Intelligent Cleanup
Inspect the workspace root (`ls -la`, `find` to depth 2–3):
1. **Verify Top-Level Structure** (per `project-organization`):
   - Only **`Assets/`**, **`Projects/`**, **`OUTPUT/`**, and **`RECAP.md`** should sit at project root.
   - Move stray files at root into their proper bucket (after checking active links):
     - `.prproj` / `.aep` → `Projects/`
     - Raw video / B-roll → `Assets/Video/` or `Assets/REEL/`
     - Graphics / logos / alpha `.mov`s → `Assets/Graphics/`
     - Audio / music / WAV stems → `Assets/Audio/`
     - Briefs / scripts / `.docx` / `.pdf` → `Assets/support docs/`
     - Final `.mp4` / `.mov` exports → `OUTPUT/`
2. **Prune Safe Junk & Flag Ambiguous Clutter**:
   - **Safe to clean automatically**: zero-byte partial files, stray agent scratch scripts/temp PNGs accidentally dropped in the project folder, obvious duplicate AME `*_1.wav` leftovers *not* referenced by AE/Premiere.
   - **Flag for user confirmation** (or archive to `OUTPUT/_Old_Roughs/`): older `Rough 1` / `v1` renders once newer versions exist, unused duplicate WAV stems (e.g., old stem superseded by `*_v2.wav`).

### Phase 2: Premiere Pro (`.prproj`) Bin Audit *(if connected/applicable)*
1. Verify only **two top-level bins** exist (`Assets/` and `OUTPUT/`), with footage in `01_Footage`, AE renders in `02_Renders`, audio in `03_Audio`, captions in `04_Captions`, and all deliverable sequences in `OUTPUT/`.
2. Capture every sequence name and duration (`list_sequences`) for `RECAP.md`.
3. Note any unexported changes (e.g., newly added/trimmed clips whose WAV dialogue stems need re-export).

### Phase 3: After Effects (`.aep`) Folder Audit & Save *(if connected/applicable)*
1. Verify only **two top-level folders** exist at AE project root (`Assets/` and `OUTPUT/`):
   - All final deliverable master comps live in `OUTPUT/`.
   - All brand dependencies (`Assets/_Dependancies` or `Assets/Dependancies`), working precomps (`Assets/Working`), footage, and audio live inside `Assets/`.
2. Check for loose items at root and move them into the right folder (without breaking comp references).
3. Capture every `OUTPUT/` master comp's exact `name`, `width×height`, `fps`, and `duration` for `RECAP.md`.
4. Save the project (`save_project` with `{}`).

### Phase 4: Write or Update `RECAP.md` at Project Root
Write `<WORKSPACE_ROOT>/RECAP.md` using the exact structure below (omit N/A sections rather than leaving empty placeholders):

```markdown
# Project Recap — <Project Title>

- **Workspace:** `<folder name>`
- **Last Updated:** YYYY-MM-DD
- **Status:** `In Progress` | `In Review` | `Delivered` | `Archived`

---

## Where We Left Off & Next Steps
- [ ] <Exact next action or pending review item>
- [ ] <Any comps still needing final render / client sign-off>

---

## Deliverables & Export Status

| # | Deliverable | Duration | Format | Latest Render in `OUTPUT/` | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `<Comp / Sequence Name>` | `0:49.3` | `1920×1080 30fps` | `OUTPUT/<filename>.mp4` | Rendered / Needs Render |

---

## What Was Done
- **Editorial (Premiere Pro):** <Clips cut, sync/Enhance Speech, trims, exported WAV stems>
- **Motion & Design (After Effects):** <Brand modules used, intro/outro theme, Bento layouts, L3s, split callouts, summary slides>
- **Color:** <Lumetri grade notes, Adjustment Layer merges, white-backdrop/exposure matches>
- **Audio:** <Dialogue LUFS target, licensed music track & path, ducking levels, ident fade (`identIn + 2.00s`)>

---

## Key Project Files
- **Premiere Pro:** `Projects/<name>.prproj`
- **After Effects:** `Projects/<name>.aep`
- **Music:** `Assets/Audio/Music/<track>`
- **Support Docs:** `Assets/support docs/<brief>`

---

## Cleanup & Project Notes / Gotchas
- **Cleanup performed:** <Files moved/archived/removed>
- **Flagged (not deleted):** <Old roughs or unused stems awaiting confirmation>
- **Gotchas for next session:** <e.g., BRAW MFR off for fast render, `*_v2.wav` cache-busting stem, internal vs master dialogue routing>

---

## Session Log
- **YYYY-MM-DD:** <1–2 line summary of session milestones>
```

### Phase 5: Concise Closeout Report to User
Reply with:
1. Clickable `file://` link to `RECAP.md`.
2. Brief bullet list of cleanup performed (disk, Premiere, AE).
3. Any flagged items (old roughs, unused stems) asking if they want them archived or deleted.
4. Top 1–2 next steps from `Where We Left Off`.
