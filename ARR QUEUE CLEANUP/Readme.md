# Multi-Arr Smart Queue Cleaner & Auto-Importer

Automatically reviews stalled, warning, or completed items sitting in the activity queues of multiple *Arr applications and either force-imports valid releases or removes and blocklists broken ones.

## Supported Applications

* Radarr (`v3` API)
* Sonarr (`v3` API)
* Whisparr (`v3` API)
* Lidarr (`v1` API)
* Chaptarr (`v1` API)
* Readarr (`v1` API)

Multiple instances of the same app (such as a separate 4K Radarr instance) are supported.

## How It Works

1. **Reads credentials automatically:** Extracts each instance's `ApiKey` and `UrlBase` directly from its `config.xml` file.
2. **Evaluates rules top-to-bottom:** Inspects queue items against an ordered list of regex rules (`QUEUE_RULES`). The first matching enabled rule wins.
3. **Takes targeted action:**
   * `AUTO_IMPORT`: Forces an import using the known target ID from the queue or download history when a release only failed due to an ambiguous title or ID match.
   * `REMOVE`: Removes the item from the queue and download client without blocklisting or re-searching (used for non-upgrades).
   * `REMOVE_AND_SEARCH`: Removes the item and triggers a fresh search without blocklisting.
   * `BLOCKLIST_AND_SEARCH`: Removes the item, adds the release to the blocklist, and triggers a replacement search (used for missing files, sample-only releases, empty files, or dead/DMCA downloads).
   * `BLOCKLIST_ONLY`: Removes and blocklists without searching again.
   * `IGNORE`: Leaves the item untouched.
4. **Deduplicates multi-episode packs:** Tracks already-processed download IDs within a run so multi-episode packs do not trigger repeated delete calls or 404 errors.

## Configuration Pointers

* **`GLOBAL_DRY_RUN`:** Set to `"Y"` to force dry-run mode across every instance while testing new rules. Set to `"N"` to respect each instance's individual `Y`/`N` flag in `ARR_INSTANCES`.
* **`LOG_ALL_DECISIONS`:** Set to `"Y"` to log skipped warnings and unmatched items, or `"N"` to log only items that match an active rule.
* **`ARR_INSTANCES`:** Configured using `::` delimiters in the format:
  `"Label :: AppType :: BaseHost :: ConfigXMLPath :: DryRun(Y/N)"`
* **`QUEUE_RULES`:** Configured using `::` delimiters in the format:
  `"RuleID :: Enabled(Y/N) :: AppFilter :: MinAgeHours :: MatchRegex :: Action"`
* **Logs:** Written to `/mnt/user/appdata/other/scripts/arrs/arr_queue_cleaner.log` (automatically rotated at `MAX_LOG_LINES`).

## Recommended Schedule

Run via **User Scripts** on a custom cron schedule such as every 15 or 30 minutes (`*/15 * * * *` or `*/30 * * * *`).
