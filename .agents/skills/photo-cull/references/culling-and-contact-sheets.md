# Culling, Clustering & Contact Sheets

## 1. Folder Discovery & Sorting
1. Call `list_folders` (`limit: 100`) to find the imported shoot folder path(s).
2. Call `get_folder_photos` with pagination (`limit: 100`, `offset: 0, 100, 200...`) until `has_more: false`.
3. **Sort by `filename` (or `dateTimeOriginal`)** before doing anything else — Lightroom's `get_folder_photos` does not guarantee strict chronological or filename order.

## 2. Automatic Session / Subject / Scene Clustering
Group sorted photos by capture-time gaps (typically `> 30 s` for studio headshots, or `> 2–5 min` for events/multi-setup shoots):
- Inspect cluster boundaries (first/last filename, count, gap after).
- Check the project workspace (`Assets/support docs/`, call sheets, shot lists, video filenames) for participant or scene names.
- Visually verify whether each time cluster is a single person/scene or if a transition occurred mid-cluster.

## 3. Parallel Stats + Preview Fetching
- Batch photo IDs into chunks of **at most 20** (the hard limit for `get_photo_stats` and `get_photo_previews`).
- Run `get_photo_stats` and `get_photo_previews` (`size: 384` or `512`) in parallel across batches.
- If `get_photo_previews` returns `complete: false`, retry `remaining_ids`.

## 4. Labeled Contact Sheets (Pillow)
To inspect 50–500+ photos accurately without losing track of IDs or overflowing context, composite offloaded preview JPEGs into 4×4 contact sheets (`16` photos/sheet) with a dark label bar under each tile:

```text
<FILENAME> (<PHOTO_ID>) S:<SHARPNESS> L:<MEAN_LUMA>
```

- Highlight `S < cluster_median * 0.65` in soft red as a **visual hint only** (not an automatic reject).
- Read the contact sheets via `read_file` and evaluate every frame visually:
  - **Clear Rejects (`flag: "reject"`)**: out of focus / motion blur, eyes closed or squinted shut, flash misfire / severe underexposure, hand blocking face, looking off-camera unintentionally, awkward mid-transition/adjustment frames.
  - **Needs a Look (`label: "yellow"`)**: sharp candid laughs, playful/editorial alternate poses, minor transition frames that might still be useful.
  - **Clean Keeps (unflagged)**: sharp focus on eyes, flattering expression, clean framing and exposure.

### Sharpness-vs-Framing Gotcha
Whole-frame Laplacian variance (`sharpness`) is heavily affected by how much blank background fills the frame:
- A sharp landscape headshot on a white seamless backdrop can score `S: 75` while a portrait crop of the exact same sharp subject scores `S: 145`.
- Only compare `S` values across photos with the **same orientation and framing**, and always confirm blur visually.

## 5. Non-Destructive Organization in Lightroom Classic
1. Create a parent collection set and numbered child collections using `create_collection` with `parent` (e.g., `parent: "Volunteer Award Headshots"`, `name: "01 - Jane Doe"`).
2. Populate each collection via `add_to_collection` (up to `1000` IDs per call).
3. Apply flags & labels in bulk:
   - `set_rating_and_flag` with `flag: "reject"` on all clear fails.
   - `set_color_label` with `label: "yellow"` on all uncertain/candid shots.
4. Record concise grouped reasons via `set_ai_metadata` (`reason: "Reject: soft focus or motion blur"`, etc.) so decisions are auditable without polluting keywords/XMP.
5. Verify with `list_collections` that all collection counts match the total photo count.
