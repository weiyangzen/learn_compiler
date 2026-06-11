# Research: sources/perfetto/ui/src/widgets/empty_state.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/empty_state.scss`
- Purpose: centered “nothing to show” presentation with large icon, title, and content slot.
- Key symbols/config: `.pf-empty-state`, `__main-icon`, `__title`, `__content`, and `--fill-height`.
- Dependencies/integration: used by `EmptyState`; theme variables drive muted coloring.
- Risks/study: root enforces single-line overflow behavior (`white-space: nowrap`), so long child content may be clipped unless it overrides that styling.
