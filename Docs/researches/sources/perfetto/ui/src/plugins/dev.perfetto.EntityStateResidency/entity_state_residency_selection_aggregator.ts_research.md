# Research: sources/perfetto/ui/src/plugins/dev.perfetto.EntityStateResidency/entity_state_residency_selection_aggregator.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.EntityStateResidency/entity_state_residency_selection_aggregator.ts`
- Purpose: area-selection aggregator for counter tracks tagged as entity-state residency, materializing a summary table over the selected window.
- Important symbols:
  aggregator id `entity_state_residency_aggregation`;
  `probe(area)` filtering by `COUNTER_TRACK_KIND` and `tags.type === 'entity_state'`;
  `getColumnDefinitions()` and `getTabName()`.
- Dependencies: aggregation interfaces, `Duration.toSeconds`, TP module `android.entity_state_residency`.
- Integration role: backs a custom area-selection tab showing time-in-state metrics for matching tracks.
- Risks:
  SQL interpolates `trackIds`, `area.start`, and `area.end` directly.
  `rate_percent` divides by `durationSec`; zero-length selections would be problematic.
  output groups by `track_id, entity_name, state_name` in the CTE then again in outer query, which is slightly redundant.
- Study notes: uses `value_at_max_ts` on negated timestamp to recover first sample in-range and computes delta from first/last residency counters.
