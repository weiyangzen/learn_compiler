# Research: sources/perfetto/ui/src/widgets/spinner.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/spinner.scss`
- Purpose: reusable CSS spinner animation.
- Key styling: `@keyframes pf-spinner-rotation`; border-top recolor creates the spinning arc; optional `.easing` changes timing function.
- Integration: consumed by `spinner.ts` and visually echoed in tree loading state.
- Risks/study notes: size is `1em`, so parent font size controls rendered spinner size.
