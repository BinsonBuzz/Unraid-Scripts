# Unraid Scripts

A collection of Bash and Python scripts built for the Unraid **User Scripts** plugin to automate media management, storage health, and streaming bandwidth control.

## Scripts in This Repository

| Script | Folder / Name | Purpose |
| :--- | :--- | :--- |
| **Array Stop (The Janitor)** | Safely stops media consumers, unmounts native FUSE/DFS cloud paths, flushes PostgreSQL databases, exports ZFS pools, and clears lock files before array shutdown. |
| **Native Storage Heartbeat** | Monitors Infinidysk V2 and Decypharr mounts, restarts failed storage backends, protects client apps when mounts drop, and runs daily Docker Compose updates. |
| **Multi-Arr Queue Cleaner** | Audits completed and stalled downloads across Radarr, Sonarr, Lidarr, Chaptarr, Readarr, and Whisparr, auto-importing valid matches and removing or blocklisting broken releases. |
| **Sonarr Season Search** | Finds monitored missing episodes in Sonarr, groups them by season, and triggers rate-limited `SeasonSearch` commands with a per-season cooldown. |
| **Silo Bandwidth Management** | Monitors remote upload bandwidth across Silo streams and applies staged bitrate caps or session management to prevent WAN saturation. |
| **Silo Intro & Credit Scheduling** | Schedules Silo intro and credit marker detection during off-peak hours and pauses scanning automatically whenever someone starts watching on Silo, Plex, or Emby. |

## General Requirements

* **Unraid** with the **User Scripts** plugin installed.
* **Docker** (used for PostgreSQL queries and transient Python execution where Unraid lacks native Python packages).
* Standard command-line tools included on Unraid (`curl`, `jq`, `flock`, `timeout`).

## General Setup Pointers

1. **Create each script in Unraid:** Open **Settings → User Scripts → Add New Script**, paste the script contents, and save.
2. **Check paths and credentials:** Review the **User Configuration** block at the top of each script to verify container names, local file paths, host URLs, and API keys.
3. **Test with Dry Run first:** Most scripts include a `DRY_RUN="Y"` (or `GLOBAL_DRY_RUN="Y"`) toggle. Run the script once in dry-run mode and check the log output before switching to live execution (`"N"`).
4. **Logs and state files:** Scripts write persistent logs and state databases under `/mnt/cache/appdata/other/scripts/` (or `/mnt/user/appdata/other/scripts/`) alongside the standard User Scripts log popup.
