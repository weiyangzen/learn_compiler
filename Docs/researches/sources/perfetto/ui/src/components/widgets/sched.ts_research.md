# Research: sources/perfetto/ui/src/components/widgets/sched.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sched.ts`
- Purpose: renders references to `sched_slice` rows and provides navigation helpers into current trace selection.
- Key symbols: `goToSchedSlice()`, `SchedRef`, `trace.selection.selectSqlEvent('sched_slice', ...)`.
- Integration: used by table/detail renderers for sched-related IDs; renders an `Anchor` with update-selection icon.
- Risks / study notes: default `switchToCurrentSelectionTab` is `true`, so using this component changes both selection and UI tab unless callers override.
