# Research: sources/perfetto/ui/src/widgets/spinner.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/spinner.ts`
- Purpose: minimal spinner component.
- Key symbols: `SpinnerAttrs {easing?, className?}`.
- Dependencies/integration: only `classNames`; renders `.pf-spinner`.
- Risks/study notes: no aria attributes or label here, so accessibility responsibility stays with caller.
