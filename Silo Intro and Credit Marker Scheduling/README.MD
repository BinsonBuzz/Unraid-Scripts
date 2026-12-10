# Silo Intro & Credit Marker Scheduler

Controls when Silo runs background intro and credit marker detection, restricting scans to off-peak hours, enforcing concurrency caps, inspecting embedded chapters first, and stopping active marker jobs immediately whenever someone starts watching media.

## How It Works

1. **Checks library coverage at startup:** Queries Silo's PostgreSQL database (`silo_server`) on every tick to log live library marker coverage (`detected / total (%) | Intros | Credits`).
2. **Enforces schedule windows, playback yield, and concurrency caps:**
   - Checks the current time against configured weekday and weekend windows.
   - Polls **Silo**, **Plex**, and **Emby** for active playback sessions.
   - If anyone is watching on any of the three servers—or if the schedule window closes—it stops the background worker, cancels any global bulk marker task, and terminates active `ffmpeg -f chromaprint` marker processes (leaving Direct Play, transcoding, and thumbnail jobs untouched).
   - Waits for a short post-playback cooldown (`RESUME_COOLDOWN_SECONDS`) after all streams stop and caps active `chromaprint` workers (`MAX_CONCURRENT_JOBS=2`) before queuing new scans.
3. **Runs a Chapter-First Scout before falling back to Silo's full scan:**
   - **Named chapter match:** Reads container chapter headers (`ffprobe -show_chapters`) for explicit labels (`Intro`, `Opening`, `Credits`, `End Credits`, `Mid-Credits`, `Post-Credits`) and writes valid timestamps directly to PostgreSQL in milliseconds.
   - **Generic numbered tail chapters (movies):** When a remux uses generic labels (`Chapter 23`, `Chapter 25`), checks tail chapters within the final 20 minutes using **subtitle dialogue density** (excluding chapters with spoken lines) and a **3-second targeted `blackdetect` probe** at each chapter boundary (`-ss <chapter_start>`), saving all confirmed credit blocks as multi-segment markers.
   - **Automatic Silo fallback:** If a file has no chapters or its chapter boundaries do not pass the checks, queues Silo's standard per-item `redetect-markers` endpoint.
4. **Processes the library in three priority steps (using watermarks & PostgreSQL fast-path):**
   - **Pre-seeded completion cache:** Syncs already-completed items directly from PostgreSQL (`media_files`) on startup to avoid redundant HTTP checks.
   - **Step 1 — New Arrivals:** Walks newly added movies and episodes from newest to oldest down to `NEWEST_ADDED_AT`.
   - **Step 2 — Newly Watched Shows:** Checks recent watch history down to `LAST_WATCHED_AT` and queues newly watched movies or episodes.
   - **Step 3 — Historical Backlog:** Walks remaining unmarked `movie-` and `episode-` rows by database ID (`BACKLOG_LAST_ID`) until the catalog is covered.

## How Detection Differs from Silo's Built-In Detector

| Detection Aspect | This Script (Chapter-First Scout) | Silo's Built-In Detector |
| :--- | :--- | :--- |
| **Named Chapters (`Intro` / `Credits`)** | Reads container headers via `ffprobe` and writes validated timestamps straight to `media_files` without decoding video/audio. | Checks explicit chapter titles first, then falls back to full-window scanning if chapters are generic. |
| **Generic Chapters (`Chapter 23`, `Chapter 25`)** | Evaluates tail chapters using subtitle cue density and a 3-second `blackdetect` probe at chapter boundaries. | Skips generic numbered chapters and scans the entire tail window sequentially. |
| **Mid-Credits & Post-Credits Scenes** | Separates silent credit rolls from spoken post-credit scenes via subtitle dialogue checks and writes multiple `marker_segments` so post-credit scenes play uninterrupted. | Typically produces a single contiguous `credits` span, which can miss mid-credits rolls or cut late when scenes interrupt credits. |
| **I/O & Network Footprint** | Seeks directly to candidate chapter cut points (`-ss`), avoiding multi-gigabyte sequential tail reads on matched remuxes. | Downloads/reads the full intro and tail windows sequentially for `blackdetect` and `chromaprint` fingerprinting when remote providers miss. |
| **Fallback Coverage** | Hands off chapterless or ambiguous files directly to Silo's `redetect-markers` API so nothing is skipped. | Runs its native remote-provider + local audio/visual pipeline on every queued item. |

## Configuration Pointers

- **Schedule Windows:** Set separate start and end hours for weekdays (Mon–Fri) and weekends (Sat–Sun) in Section 1.0 (e.g., `02:00–17:00` weekdays and `03:00–11:00` weekends).
- **Chapter-First & Concurrency Tuning:** Toggle `ENABLE_CHAPTER_FIRST="true"`, adjust `MAX_CONCURRENT_JOBS=2`, or tune `CHAPTER_TAIL_WINDOW_SECONDS` / `CHAPTER_BLACKDETECT_SAMPLE_SECONDS` in Section 1.0.
- **API Endpoints & Keys:** Verify host URLs and API keys for **Silo** (`:8090` / `:8097`), **Plex**, and **Emby** in the top configuration section.
- **Watermark State & Manual Reset:** Progress watermarks and completion caches are stored in `/mnt/cache/appdata/other/scripts/silo/` (`marker_watermarks.env` and `attempted_marker_items.txt`). To reset and audit from scratch, temporarily set `FORCE_RESET="Y"` for a single manual run (disable cron first so it does not reset every minute).
- **Logs:** Foreground status and recent worker lines print to the User Scripts log window; full background worker activity is logged to `/mnt/cache/appdata/other/scripts/silo/marker_scheduler.log`.

## Recommended Schedule

Run via **User Scripts** every minute (`* * * * *`). Each 1-minute tick acts as a fast gatekeeper and launches or stops the background worker automatically as needed.
