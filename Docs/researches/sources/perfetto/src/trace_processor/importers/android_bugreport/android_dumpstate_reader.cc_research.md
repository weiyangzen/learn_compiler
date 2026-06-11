# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_reader.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_reader.cc`
- Purpose: line-oriented importer for Android dumpstate text files. It classifies lines into top-level dumpstate sections, forwards log/batterystats lines to specialized readers, and records every raw line into `android_dumpstate`.
- Important symbols/config: `Section` state machine recognizes `DUMPSYS`, log sections, `BLOCK STAT`, and `CHECKIN BATTERYSTATS`; special-case detection of standalone checkin batterystats begins on `9,0,i,vers,`.
- Dependencies/integration: owns an `AndroidBatteryStatsReader`, lazily creates a `BufferingAndroidLogReader`, updates `TraceStorage::android_dumpstate_table`, and opportunistically sets timezone offset from `alarm` dumpsys output via `clock_tracker`.
- Risks/study notes: section/service parsing is marker-driven and format-sensitive; timezone extraction only works for the exact `nowRTC=... nowELAPSED=...` line shape; raw-line insertion happens for all sections, so noisy dumpstates still expand storage even if higher-level parsing ignores content.
