# Research: sources/perfetto/ui/src/widgets/linear_progress.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/linear_progress.scss`
- Purpose: styling and animations for a thin indeterminate linear progress bar.
- Key symbols/config: `.pf-linear-progress`, modifier `.pf-linear-progress--anim`, and `indeterminate`/`indeterminate-short` keyframes using pseudo-elements.
- Dependencies/integration: consumed by `LinearProgress`.
- Risks/study: implemented as a 1px-high overlay with `margin-bottom: -1px`, so stacking with adjacent borders is intentional and fragile.
