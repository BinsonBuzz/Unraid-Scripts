# Silo Adaptive Bandwidth Sentinel

Monitors active remote playback bandwidth on Silo and applies staged upload traffic management so concurrent remote streams do not saturate your WAN upload link.

## How It Works

1. **Runs as a lightweight cron check:** Executes a single pass inside a transient `python:3.11-slim` Docker container (using Python's built-in standard library, with no `pip` installs required) so Unraid requires no native Python packages.
2. **Measures live remote egress:** Queries Silo's admin API (`http://192.168.1.1:8090/api/v2/admin/sessions?include_egress=true`) and calculates real throughput from byte deltas between runs, separating local LAN streams from remote egress.
3. **Protects local and VIP users:** Automatically exempts local LAN playback as well as server `owner` / `admin` accounts and users in `VIP_GROUP_ID`.
4. **Escalates in stages when thresholds are crossed:** Applies progressive bitrate caps and stream management across device tiers (`Mobile` → `Tablet` → `Web` → `TV`) starting with the highest-bitrate remote streams first.
5. **De-escalates smoothly:** Uses consecutive below-threshold run counters (`DEESCALATE_RUNS_REQUIRED`) and cooldown timers (`KILL_COOLDOWN_RUNS`) to avoid rapid quality switching, and sends optional Discord alerts when throttling triggers.

## Configuration Pointers

* **`SILO_URL` & `SILO_API_KEY`:** Set `SILO_URL` to Silo's native admin listener (`http://192.168.1.1:8090`, not the Jellyfin compatibility port) and supply an unscoped Admin API key.
* **`VIP_GROUP_ID`:** Set the Access Group ID for household or priority users who should be throttled last.
* **Thresholds & Caps:** Adjust `STAGE1_MIN_MBPS` through `STAGE4_MIN_MBPS` to match your WAN upload capacity, and tune `CAP_MOBILE_KBPS`, `CAP_TABLET_KBPS`, `CAP_WEB_KBPS`, and `CAP_TV_KBPS` for each device tier.
* **Logs & State:** Telemetry and throttling actions print to both the User Scripts log popup and `/mnt/cache/appdata/other/scripts/silo/bandwidth_sentinel.log`, with state persisted in `sentinel_state.json`.

## Recommended Schedule

Set to run via **User Scripts** every minute (`* * * * *`) using **Run Script** (do not use *Run in Background*, as each run completes in under a second).
