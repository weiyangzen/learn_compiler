# Research: sources/perfetto/ui/src/widgets/stack.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/stack.scss`
- Purpose: generic stack layout primitives for vertical/horizontal flex layouts and fixed/auto children.
- Key styling: `.pf-stack` supports orientation, spacing modifiers, wrap, inline, fill-height; `.pf-stack-auto` grows/shrinks, `.pf-stack-fixed` does not.
- Integration: used by chip rows and other widget layouts.
- Risks/study notes: `fill-height` forces `overflow-y: hidden`, which may clip children if callers expect scrolling.
