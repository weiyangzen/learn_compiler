# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/power_rails.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/power_rails.sql`
Purpose: intervalizes power-rail energy counters and exposes rail metadata. Key symbols: `android_power_rails_counters`, `android_power_rails_metadata`; dependency is `counters.intervals`. Integration role: gives both time-series power estimates (`average_power`, `energy_delta`) and descriptive track metadata for ODPM hardware rails. Risks/study: only works on devices with `power_rails` tracks; `average_power` is derived from adjacent samples, so zero/odd durations would be problematic if present.
