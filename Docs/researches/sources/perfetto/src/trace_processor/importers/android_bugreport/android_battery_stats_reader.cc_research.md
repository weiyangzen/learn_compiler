# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_battery_stats_reader.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_battery_stats_reader.cc`
- Purpose: line-oriented parser for `dumpsys batterystats -c` checkin output, translating history lines into timestamped `AndroidDumpstateEvent`s for the sorter.
- Important symbols: `StringToStatusOrInt64`, `AndroidBatteryStatsReader::ParseLine`, `ProcessBatteryStatsHistoryEvent`, `SendToSorter`.
- Dependencies: string splitting/conversion utilities, clock tracker, sorter stream, dumpstate event/parser types, and clock snapshot proto enums.
- Integration role: bridges battery-stats textual records into the shared Android dumpstate event parsing path. It also owns `AndroidBatteryStatsHistoryStringTracker`, which the downstream parser uses.
- Risks: `current_timestamp_ms_` is incrementally updated and not visibly initialized in the constructor/header, so correctness depends on class default initialization elsewhere; in the visible header it is an uninitialized `int64_t`. `SetStringPoolItem` return value is ignored for `hsp` lines. Quoted-CSV handling is intentionally partial and assumes the quoted string is the last field.
- Study notes: `"9"` is treated as mandatory leading version token per line; `"hsp"` updates the string pool, `"h"` handles timestamp deltas and `:TIME:` adjustments, and `"0,i,vers,...` records battery-stats version. Events are converted from REALTIME clock to trace time before pushing to the sorter.
