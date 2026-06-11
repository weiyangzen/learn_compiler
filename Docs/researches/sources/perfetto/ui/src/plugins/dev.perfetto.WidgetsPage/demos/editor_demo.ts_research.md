# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/editor_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/editor_demo.ts`
- Purpose: demo plus minimal docs for the `Editor` widget with optional Perfetto SQL syntax highlighting and readonly/fill-height toggles.
- Important symbols/config: `EditorDemo` class component holding `state.text`, `parseAndPrintTree(text)` on every update, `key: \`${language}-${readonly}\`` to remount on option changes.
- Dependencies/integration: `Editor`, Perfetto SQL parser helper, `EnumOption`, `CodeSnippet`.
- Risks/study notes: parsing on every `onUpdate` is useful for exercising the language layer but could be noisy or expensive; `readonly` defaults to true in the demo even though docs show editable use.
