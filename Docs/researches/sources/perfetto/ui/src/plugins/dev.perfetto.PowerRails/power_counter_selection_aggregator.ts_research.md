# Research: sources/perfetto/ui/src/plugins/dev.perfetto.PowerRails/power_counter_selection_aggregator.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.PowerRails/power_counter_selection_aggregator.ts`
Purpose: area-selection aggregator for power-rail counters. Important symbols are `PowerCounterSelectionAggregator`, `probe()`, and `getColumnDefinitions()`. Dependencies: aggregation interfaces, `Duration.toSeconds`, selection track tags, engine query helpers, and SQL module `android.power_rails`. Integration role: when selected tracks are tagged `type === 'power_rails'`, it materializes a temp table computing first/last sample delta energy and average power over the selected interval. Risks/study notes: it divides by `durationSec`, so zero-length selections would matter if allowed upstream. It uses `GROUP BY track_id` after joining metadata and derives “first” with `value_at_max_ts(-ts, value)`.
