# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/grid_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/grid_demo.ts`
- Purpose: comprehensive `Grid` demo covering flat tables, virtualization, header/cell context menus, sorting affordances, wrapping, action buttons, and tree-style indentation/chevrons.
- Important symbols/config: `renderGrid()`, `HierarchicalGridDemo`, `renderSimpleGridDemo`, `VirtualGridDemo`, `GridHeaderCell`, `GridCell`, `GridRow`, `languages` sample data, `treeDemo`, `virtualize`, `contextMenus`, `sortArrows`.
- Dependencies/integration: depends on low-level `Grid` APIs, `MenuItem`, `Button`, icons/intents, and the widget-showcase/docs helpers.
- Integration role: acts as the unopinionated-table reference, contrasting with the more structured `DataGrid`.
- Risks: many actions use `alert`, `console`, or `navigator.clipboard`; virtualization data loading is synthetic and immediate, not async. Tree expansion state is closure-local and initialized with fixed expanded nodes.
- Study notes: shows the intended split between raw vnode-based row rendering and bootstrapped cell/header components that add resizing/menu/sort/tree ergonomics.
