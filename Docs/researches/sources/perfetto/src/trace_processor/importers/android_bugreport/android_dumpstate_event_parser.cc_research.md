# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event_parser.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event_parser.cc`
- Purpose: parses `AndroidDumpstateEvent::kBatteryStatsHistoryEvent` payloads into Perfetto counters/slices for battery stats history, battery counters, and wakelocks. Entry flow is `Parse` -> `ProcessBatteryStatsHistoryItem` -> specialized sub-parsers.
- Important symbols/config: local translation tables map short checkin keys (`Enl`, `Pcn`, `Bs`, `Bp`, etc.) to stable event/state names and numeric enums; `StringToStatusOrInt64` centralizes integer parsing; track creation uses `track_tracker`, `slice_tracker`, `event_tracker`, and `track_compressor`.
- Dependencies/integration: depends on `AndroidBatteryStatsHistoryStringTracker` for history-string IDs -> `(uid,string)` lookup and version gating; emits into common track blueprints such as `kAndroidBatteryStatsBlueprint`, `kBatteryCounterBlueprint`, and `kAndroidScreenStateBlueprint`.
- Risks/study notes: parser is intentionally strict and returns `ErrStatus("Unhandled battery stats event")` for unknown records, so new Android keys can become hard failures; screen state remaps `0/1` to `1/2` to match another track convention; wakelock end events require battery stats version >= 36 because the HSP index is used as the overlap-disambiguating cookie.
