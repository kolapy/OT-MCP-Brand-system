---
name: project-organization
description: >-
  Standardized folder hierarchy, internal bin layout, and file-naming conventions across disk
  storage, Adobe Premiere Pro (.prproj), and Adobe After Effects (.aep). ALWAYS reference this
  skill when creating, organizing, importing assets into, or rendering out of any video or
  motion graphics project so every project stays cleanly structured with only two top-level
  buckets (Assets and OUTPUT).
---

# Project Organization Standard (`project-organization`)

Universal, project-agnostic organization rules for **disk storage**, **Premiere Pro**, and **After Effects**. Follow these rules on **every** video or motion graphics project—never leave loose files, sequences, or comps sitting at the root of a project panel or drive folder.

---

## 1. Disk / Drive Folder Structure

Every project lives in its own root folder named `Video#<ID> - <Client/Partner> - <Project Title>` (avoid trailing spaces or non-breaking spaces in folder names):

```text
Video#<ID> - <Client/Partner> - <Project Title>/
├── Assets/
│   ├── REEL/                  # Raw camera footage (Cam A, Cam B, B-roll)
│   ├── Graphics/              # Rendered AE graphics (.mov w/ alpha) + partner/client logo subfolder
│   │   └── <Partner Name>/    # Source logos (.png, .svg, .ai) and dark-bg variants (*_white.png)
│   ├── Audio/                 # Music beds (in track subfolder), VO, SFX
│   └── Captions/              # (When used) generated .srt files and .prtextstyle references
├── Projects/                  # Working Adobe project files (.prproj, .aep)
│   ├── Video<ID> - <Client> - PR.prproj
│   └── Video<ID> - <Client> - Brand Graphics.aep
└── OUTPUT/                    # Final exported deliverables (.mp4, .mov, sidecar .srt)
```

### Disk Hygiene Rules
- **Versioned graphic re-renders**: When re-rendering a graphic (`.mov`) that Premiere Pro already has open, write to a versioned filename (`<Name>_v2.mov`, `<Name>_v3.mov`) inside `Assets/Graphics/` and call Premiere's `relink_media` instead of overwriting the open file in place.
- **Keep original logos untouched**: When creating a dark-background white-text variant of a partner logo, save it alongside the original as `<LogoName>_white.png` inside `Assets/Graphics/<Partner Name>/`.
- **No scratch/temp files in project folders**: Store scratch previews, frame dumps, or helper scripts in your agent scratch directory—never inside `Assets/`, `Projects/`, or `OUTPUT/`.

---

## 2. Premiere Pro Internal Bin Structure (`.prproj`)

Keep the Premiere Project panel strictly organized under **only two top-level bins** (`Assets` and `OUTPUT`)—zero loose footage or sequences at root:

```text
├── Assets/
│   ├── 01_Footage/            # Camera reels (Cam A, Cam B), B-roll, raw video clips
│   ├── 02_Renders/            # Rendered AE motion graphics (Intros, L3s, Idents, Transitions)
│   ├── 03_Audio/              # Music beds, SFX, VO
│   └── 04_Captions/           # (When used) imported .srt files and .prtextstyle assets
└── OUTPUT/                    # All deliverable sequences (Main Edit, Social Clip 1..N)
```

### Premiere Rules
- **Start new Premiere projects from `OT MASTERS Template`**: Copy `/Users/grjohns/Library/CloudStorage/OneDrive-OpenText/Animated Asset Library/_OT templates/OT MASTERS Template/OT MASTERS Template - 2026.prproj` (or `OT MASTERS Template - Clean.prproj`) into `Projects/` and rename it `Video<ID> - <Client> - PR.prproj`. Respect its labeled audio tracks and 8-channel submix routing (`DIA1`/`DIA2` → `DIA-Sub` Ch 3–4, `MUS1`/`MUS2` → `MUS-Sub` Ch 5–6, `SFX1`–`SFX3`/`BG` → `SFX-BG--SUB` Ch 7–8, all sent to `STERO MASTER` Ch 1–2) and apply a **`-3 dB` Hard Limiter** on the overall mix in the Audio Track Mixer.
- Always pass `binName` when calling `import_media` so new assets land directly inside the right numbered `Assets/0X_*` bin instead of root.
- Keep **all** final deliverable sequences inside `OUTPUT/`.
- When updating an AE graphic in `Assets/02_Renders/`, use `relink_media(projectItemId, "<path>_v2.mov")` so the existing project item stays in `02_Renders/` and updates every sequence cleanly without decode errors.

---

## 3. After Effects Internal Folder Structure (`.aep`)

Keep the After Effects Project panel strictly organized under **only two top-level folders** (`Assets` and `OUTPUT`)—zero loose comps or footage at root:

```text
├── Assets/
│   ├── Dependancies/          # Imported canonical brand/template .aep modules (do not edit in place)
│   ├── gfx/                   # Partner logos, static images, SVGs, illustrations
│   ├── Footage/               # (When used) video clips / B-roll
│   └── Audio/                 # (When used) music beds, SFX, VO
└── OUTPUT/                    # All final renderable comps (Main Intro, Social Intros, L3s)
```

### After Effects Rules
- When importing partner logos or graphics via `import_footage`, always pass `folder: "Assets/gfx"` (or move the item into `Assets/gfx` via `set_item`).
- Always place every duplicated/custom renderable comp (`Intro_*`, `L3_*`, etc.) inside `OUTPUT/`—never leave them loose at root.
- Keep canonical brand templates untouched inside `Assets/Dependancies/`.

---

## 4. Quick Audit Checklist (Run When Opening or Finishing Any Project)
1. **Disk**: Are all `.prproj`/`.aep` files in `Projects/`, all rendered `.mov`s in `Assets/Graphics/`, all logos in `Assets/Graphics/<Partner>/`, and all final exports in `OUTPUT/`?
2. **Premiere**: Are there only two top-level bins (`Assets` and `OUTPUT`), with footage in `01_Footage`, AE renders in `02_Renders`, audio in `03_Audio`, and deliverable sequences in `OUTPUT`?
3. **After Effects**: Are there only two top-level folders (`Assets` and `OUTPUT`), with imported logos/graphics in `Assets/gfx`, templates in `Assets/Dependancies`, and renderable comps in `OUTPUT`?
