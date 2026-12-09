# Silo Intro & Credit Marker Scheduler

Controls when Silo runs background intro and credit marker detection, restricting scans to off-peak hours and cancelling active marker jobs immediately whenever someone starts watching media.

## How It Works

1. **Checks library coverage at startup:** Queries Silo's PostgreSQL database (`silo_server`) to log current library marker coverage (`detected / total (%) | Intros | Credits`) at the start of each tick.
2. **Enforces schedule windows and playback yield:**
   * Checks the current time against configured weekday and weekend windows.
   * Polls **Silo**, **Plex**, and **Emby** for active playback sessions.
   * If anyone is watching on any of the three servers—or if the schedule window closes—it immediately cancels running global (`detect_intro_markers`) and targeted marker jobs via Silo's admin API (while leaving on-demand playback detection untouched).
   * Waits for a short post-playback cooldown after all streams stop before resuming background work.
3. **Processes the library in three priority steps (using watermarks):**
   * **Step 1 — New Arrivals:** Walks newly added movies and episodes from newest to oldest down to `NEWEST_ADDED_AT`.
   * **Step 2 — Newly Watched Shows:** Checks recent watch history down to `LAST_WATCHED_AT` and queues all episodes of any newly watched series.
   * **Step 3 — Historical Backlog:** Resumes auditing older items from `BACKLOG_ADDED_AT` until the entire catalog is covered.

## Configuration Pointers

* **Schedule Windows:** Set separate start and end hours for weekdays (Mon–Fri) and weekends (Sat–Sun) in the script's configuration block (e.g., `03:00–14:00` / `03:00–15:00` weekdays and `03:00–10:00` weekends).
* **API Endpoints & Keys:** Verify the host URLs and API keys for **Silo** (`:8090`), **Plex**, and **Emby** in the top configuration section.
* **Watermark State & Manual Reset:** Progress watermarks are stored in `/mnt/cache/appdata/other/scripts/silo/marker_watermarks.env`. To reset all watermarks and audit the catalog from scratch, run the script with `--reset` or delete `marker_watermarks.env`.
* **Logs:** Foreground status prints to the User Scripts log window; background worker activity is logged to `/mnt/cache/appdata/other/scripts/silo/marker_scheduler.log`.

## Recommended Schedule

Run via **User Scripts** every minute (`* * * * *`). Each 1-minute tick acts as a fast gatekeeper and launches or stops the background worker automatically as needed.
