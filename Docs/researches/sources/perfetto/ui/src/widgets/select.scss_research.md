# Research: sources/perfetto/ui/src/widgets/select.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/select.scss`
- Purpose: themed wrapper styles for native `<select>`.
- Key styling: compact bordered control with min width, hover/focus border transitions, disabled opacity/pointer blocking.
- Integration: consumed by `select.ts`.
- Risks/study notes: deliberately opinionated `min-width: 80px`; keeps native select behavior rather than custom popup semantics.
