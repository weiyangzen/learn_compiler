# Research: sources/perfetto/ui/src/widgets/editor.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/editor.scss`
- Purpose: minimal wrapper styling for embedded CodeMirror editor instances.
- Key symbols/config: `.pf-editor`, `.cm-editor`, `.cm-scroller`, and `pf-editor--fill-height`.
- Dependencies/integration: expects CodeMirror DOM structure from `editor.ts`.
- Risks/study: font and height styling are intentionally shallow; deeper CodeMirror theming comes from runtime extensions, not SCSS here.
