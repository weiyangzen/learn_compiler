# Research: sources/perfetto/ui/src/widgets/button.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/button.scss`
- Purpose: core button styling for variants, intents, compact/icon-only modes, loading spinner, button bars, and grouped buttons.
- Key symbols/config: `filled-color-scheme` mixin, `pf-spinner-rotation` keyframes, variant classes `pf-button--filled|outlined|minimal`, state classes like `pf-button--loading`, `pf-active`, `pf-compact`, `pf-icon-only`.
- Dependencies/integration: consumes theme mixins/functions and CSS vars; class contracts match `Button`, `ButtonBar`, and `ButtonGroup`.
- Risks/study: loading state hides label/icons via `visibility: hidden`; button-group border merging assumes adjacent `.pf-button` siblings and 1px outlined borders.
