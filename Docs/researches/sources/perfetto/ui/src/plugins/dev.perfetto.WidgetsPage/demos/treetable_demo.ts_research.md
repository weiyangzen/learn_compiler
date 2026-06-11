# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/treetable_demo.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/treetable_demo.ts`
- Purpose: demo page for the `TreeTable` widget using a small in-memory file hierarchy.
- Important symbols: local `File` interface, nested `files` sample data, `renderTreeTable()`, and `TreeTableAttrs<File>` with `rows`, `getChildren`, and three columns.
- Dependencies/integration: Mithril rendering, `TreeTable` from `components/widgets/treetable`, and `renderWidgetShowcase()` to embed the demo inside the widgets showcase plugin.
- Risks/study notes: purely static demo data; good reference for generic typing and hierarchical row wiring. It exercises recursive children but not sorting, selection, or large-data behavior.
