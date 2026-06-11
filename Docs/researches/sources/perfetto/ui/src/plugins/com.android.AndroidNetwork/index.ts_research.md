# Research: sources/perfetto/ui/src/plugins/com.android.AndroidNetwork/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidNetwork/index.ts`
- Purpose: command-only plugin for creating ad hoc debug tracks for battery event slices and computed network activity.
- Key symbols: `addSimpleTrack()`, commands `com.android.AddBatteryEventsTrack` and `com.android.AddNetworkActivityTrack`.
- Dependencies: `addDebugSliceTrack`, `Trace.omnibox`, trace metrics via `RUN_METRIC('android/network_activity_template.sql', ...)`.
- Integration role: user-driven exploratory tooling rather than automatic track registration.
- Risks/study notes: user input is interpolated directly into SQL/metric args; `SELECT IMPORT('android.battery_stats')` differs from the more common `INCLUDE PERFETTO MODULE`; network activity view names are timestamp-suffixed to avoid collisions.
