# Research: sources/perfetto/ui/src/widgets/radio_group.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/radio_group.scss`
- Purpose: segmented-button radio-group styling with intent colors and disabled/fill-width variants.
- Key styling: inline-flex container with background tint; `.pf-radio-group__button.pf-active` gets card-like selected state; intent modifiers recolor active button.
- Integration: matches classes from `radio_group.ts`.
- Risks/study notes: disabled mode works by applying `pointer-events: none` to all descendants, which is simple but heavy-handed.
