# Research: sources/perfetto/ui/src/widgets/multiselect_input.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/multiselect_input.scss`
- Purpose: visual shell for an input-driven multi-select with chips and a popup list.
- Key styling: root uses flex-wrap chip layout, border/focus states, and `__popup`/`__scroller`/`__option-row` sub-elements; `__option-row--selected` highlights keyboard-hovered option.
- Integration: meant to pair directly with `multiselect_input.ts` BEM class names.
- Risks/study notes: popup height is hard-capped at `300px`; selected-row styling depends on a transparent `color_active()` mix, so theme behavior matters.
