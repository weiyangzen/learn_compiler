# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tag_input_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tag_input_demo.ts`
- Purpose: demo for `TagInput` add/remove behavior with optional left icon.
- Important symbols/config: local `TagInputDemo()` closure with `tags` array and `tagInputValue`, handlers `onTagAdd`, `onChange`, `onTagRemove`.
- Dependencies/integration: `TagInput` and showcase utilities.
- Risks/study notes: tags are mutable closure state, so the component itself owns the collection. This is a better behavioral example than many purely visual demos.
