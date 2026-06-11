# Research: sources/perfetto/ui/src/widgets/flamegraph.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/flamegraph.scss`
- Purpose: extensive layout/styling for the flamegraph widget, its filter bar, tooltip popup, and filter-builder popup.
- Key symbols/config: `.pf-flamegraph`, `.filter-bar`, `.pf-tag-input` overrides, `.pf-flamegraph-tooltip-popup`, and `.pf-filter-builder` sub-elements.
- Dependencies/integration: tightly coupled to many classes emitted by `flamegraph.ts`, plus shared widget classes like `.pf-chip`, `.pf-button-bar`, `.pf-select`.
- Risks/study: several selectors reach into child widget internals (`.pf-tag-input .pf-stack`, `.pf-chip`, `.pf-select`), so refactors in those widgets can break flamegraph layout.
