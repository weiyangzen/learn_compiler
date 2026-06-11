# Research: sources/perfetto/ui/src/components/widgets/charts/scorecard_unittest.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/scorecard_unittest.ts`
Purpose: Unit coverage for scorecard formatting behavior rather than rendering. Important checks: undefined to em dash, passthrough for strings, locale-tolerant numeric formatting, max-two-decimal policy, custom formatter precedence, and correct handling of zero/negative values. Dependencies/integration: exercises exported `formatDisplayValue` only. Risks/study notes: tests intentionally avoid exact locale assertions, so they validate behavior shape rather than specific output strings.
