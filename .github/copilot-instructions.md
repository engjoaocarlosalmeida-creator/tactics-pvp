# Workspace Agent Rules (250K TPM Free Tier Safe)
- **Chunked Reads Only:** Read strictly 1 file per turn, max 150 lines via `view_range`.
- **15s Pacing:** Run `Start-Sleep -Seconds 15` before any second read or edit to stay under 250K TPM.
- **Terse Terminal Output:** Keep terminal stdout under 15 lines; never dump full logs or huge tracebacks.
- **Session Cap:** Complete task within 4 turns max; never combine full audit + edit + test script in one session.
- **Project Paths:** Python=`J:\TacticsPVP_Art\AI\venv\Scripts\python.exe` (always run `-m py_compile` after edits); Blender=`C:\Program Files\Blender Foundation\Blender 5.2\blender.exe`. Never touch third-party custom nodes.
