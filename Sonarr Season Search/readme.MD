# Sonarr Missing Season Search

Finds monitored missing episodes in Sonarr, groups them into unique `(Series, Season)` pairs, and triggers a single `SeasonSearch` command per season rather than flooding indexers with individual episode searches.

## How It Works

1. **Safety guards first:** Uses `flock` to prevent overlapping runs, and automatically defers if **CA Appdata Backup** is active, `/var/run/media_maintenance.lock` exists, or the `sonarr` Docker container is stopped.
2. **Auto-detects Sonarr settings:** Reads `ApiKey` and `UrlBase` directly from Sonarr's `config.xml` unless hardcoded in the script.
3. **Fetches missing episodes cleanly:** Queries `/api/v3/wanted/missing` with `includeSeries=true` so show titles and missing counts are gathered in one pass without timing out on large libraries.
4. **Applies cooldowns and batch limits:** Skips seasons already searched within `COOLDOWN_HOURS`, caps each run at `MAX_SEASONS_PER_RUN`, and pauses `DELAY_SECONDS` between API calls to protect Prowlarr and indexers from rate limits.
5. **Logs and notifies:** Records searched seasons in a local state file and sends a summary notification via Unraid's notification system.

## Configuration Pointers

* **`SONARR_HOST` & `SONARR_CONFIG`:** Point to Sonarr's base host/port (e.g., `http://192.168.1.1:8989`) and `config.xml` path. `SONARR_API_KEY` can be left blank for automatic extraction.
* **`SKIP_SPECIALS`:** Set to `"true"` to ignore Season 0 (Specials) or `"false"` to include them.
* **`MAX_SEASONS_PER_RUN` & `DELAY_SECONDS`:** Control batch size (default `25`) and pause between requests (default `5` seconds). Set `MAX_SEASONS_PER_RUN=0` for unlimited.
* **`COOLDOWN_HOURS`:** Prevents re-searching the same season within the configured window (default `24` hours). State is stored in `/mnt/cache/appdata/other/scripts/sonarr/season_search_history.db`.
* **`DRY_RUN`:** Set to `"Y"` to preview matching seasons in `/mnt/cache/appdata/other/scripts/sonarr/season_search.log` without triggering searches.

## Recommended Schedule

Run in the background via **User Scripts** on a custom cron schedule (for example, every 6 hours `0 */6 * * *` or once daily `0 2 * * *`).
