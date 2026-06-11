# Research: sources/perfetto/ui/src/components/widgets/charts/common.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/common.ts`
- Purpose: tiny shared entrypoint for chart styles and legend-position typing.
- Important symbols/config: imports `./charts.scss`; exports `LegendPosition = 'top' | 'right' | 'bottom'`.
- Dependencies: SCSS side effect.
- Integration role: ensures consumers pulling common chart types also pull shared styling.
- Risks: none beyond side-effect import expectations.
- Study notes: legend-position domain is intentionally small and matches `buildLegendOption()` branches.
