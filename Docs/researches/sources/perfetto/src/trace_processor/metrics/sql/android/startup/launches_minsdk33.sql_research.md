# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches_minsdk33.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches_minsdk33.sql`
- Purpose: derives launches from newer async `launchingActivity#*` slices plus completion instant events carrying package and startup type.
- Important symbols: `launch_async_events`, `launch_complete_events`, `STR_SPLIT`, `SUBSTR(name, 19)`, mapping completion suffixes to `hot`/`warm`/`cold`.
- Dependencies/integration: depends on `slice` naming conventions introduced in newer Android traces; inserts normalized rows into `launches`.
- Risks/study notes: parsing is string-format dependent; completion grouping uses `MIN(ts)` per `(id, package, type)` which assumes duplicate completion markers should collapse.
