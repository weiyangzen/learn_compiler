# Research: sources/perfetto/ui/src/components/widgets/charts/scorecard.scss

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/scorecard.scss`
Purpose: Styling for a KPI/scorecard widget with centered label/value/loading states. Important configuration: `.pf-scorecard--fill` makes it stretch to parent size; label uses muted uppercase microcopy styling, value uses large bold typography, loading reserves `min-height: 40px`. Dependencies/integration: paired directly with `scorecard.ts` and theme CSS variables like `--pf-color-text-muted`. Risks/study notes: very simple layout, but long values rely on `word-break: break-word`, which may split formatted numbers/units awkwardly.
