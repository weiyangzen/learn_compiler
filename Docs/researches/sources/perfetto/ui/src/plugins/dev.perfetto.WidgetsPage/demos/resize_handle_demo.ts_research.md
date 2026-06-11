# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/resize_handle_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/resize_handle_demo.ts`
- Purpose: interactive docs for `ResizeHandle` in vertical and horizontal orientations.
- Important symbols/config: `ResizeHandleDemo` class state (`verticalHeight`, `horizontalWidth`), `direction`, `onResize(deltaPx)`, min-clamping with `Math.max`.
- Dependencies/integration: `ResizeHandle`, `CodeSnippet`, Mithril class component.
- Risks/study notes: explicit `m.redraw()` shows the widget likely emits raw drag deltas rather than managing container layout itself; good reference for host-managed panel sizing.
