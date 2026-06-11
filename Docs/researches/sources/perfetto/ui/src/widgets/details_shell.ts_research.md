# Research: sources/perfetto/ui/src/widgets/details_shell.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/details_shell.ts`
- Purpose: consistent wrapper for detail panels with title, description, action slot, and content region.
- Key symbols: `DetailsShellAttrs`, `DetailsShell.view()`, and conditional `pf-fill-height` via `classNames`.
- Dependencies/integration: only depends on Mithril and `details_shell.scss`.
- Risks/study: `fillHeight` defaults to `true`, so consumers opt out rather than opt in.
