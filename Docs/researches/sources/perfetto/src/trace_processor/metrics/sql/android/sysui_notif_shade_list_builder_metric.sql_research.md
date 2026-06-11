# Research: sources/perfetto/src/trace_processor/metrics/sql/android/sysui_notif_shade_list_builder_metric.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/sysui_notif_shade_list_builder_metric.sql`
- Purpose: emits performance summaries for `ShadeListBuilder.buildList` slices, plus subsets with inflation or node-modification descendants.
- Important symbols: `shade_list_builder_all`, `slices_id_with_inflation_descendants`, `slices_id_with_modification_descendants`, and final proto view `sysui_notif_shade_list_builder_metric_output`.
- Dependencies/integration: runs `android/sysui_notif_shade_list_builder_slices.sql`; packages summary stats and raw duration lists into SysUI-specific metric protos.
- Risks/study notes: descendant detection is name-based and narrow; grouping keeps one row per parent slice name, so cross-name comparisons depend on stable naming.
