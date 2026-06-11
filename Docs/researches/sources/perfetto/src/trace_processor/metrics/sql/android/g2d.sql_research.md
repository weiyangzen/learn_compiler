# Research: sources/perfetto/src/trace_processor/metrics/sql/android/g2d.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/g2d.sql`
A small orchestrator that runs `g2d_duration.sql` twice for `sw` and `hw`, then wraps the two metric rows into `G2dMetrics`. Main integration symbols are `g2d_sw_duration_metric`, `g2d_hw_duration_metric`, and `g2d_output`. Study note: all real work lives in the templated helper; this file is only composition.
