# Research: sources/perfetto/ui/src/widgets/select.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/select.ts`
- Purpose: trivial Mithril wrapper for a styled native `<select>`.
- Key symbols: none beyond forwarding `HTMLInputAttrs`.
- Dependencies/integration: imports the SCSS and emits `select.pf-select`.
- Risks/study notes: behavior is entirely delegated to native select and supplied attrs/children.
