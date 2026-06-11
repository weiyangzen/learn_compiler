# Research: sources/perfetto/ui/src/components/widgets/charts/scorecard.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/scorecard.ts`
Purpose: Pure Mithril scorecard widget for one metric, independent of ECharts. Important symbols: `ScorecardAttrs`, `Scorecard`, `formatDisplayValue`, `defaultFormatNumber`; loading only shows `Spinner` when `isPending` is true and `value` is still `undefined`, otherwise stale/current values remain visible. Dependencies/integration: uses `classNames`, `Spinner`, and `scorecard.scss`; likely shares loader output shape with `single_value_loader.ts`. Risks/study notes: numeric formatting is locale-sensitive and limited to two decimals; undefined maps to em dash while empty string is rendered literally.
