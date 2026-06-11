# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_powrails.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_powrails.sql`
Loads `android.power_rails`, converts rail timestamps from ns to ms, derives coarse average/total energy deltas per rail, and emits `AndroidPowerRails`. Core views are `power_rails_counters`, `avg_used_powers`, `power_rails_view`, and `android_powrails_output`; dependencies are `android_power_rails_counters` and `AndroidPowerRails_*` proto constructors. Integration role is whole-trace rail-energy reporting; risks/study notes: `avg_used_powers` only compares first/last samples per rail rather than averaging the full series, `power_rails_view` groups by `name` while selecting `ts` for ordering, and the `WITH RECURSIVE name` CTE is unused.
