# Research: sources/perfetto/ui/src/widgets/drawer_panel.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/drawer_panel.ts`
- Purpose: composite panel with main content above a resizable/collapsible bottom drawer, supporting simple content mode or tabbed mode.
- Key symbols: `Tab`, `DrawerTab`, `DrawerPanelVisibility`, `DrawerPanel`, drag state (`dragStartY`, `heightWhenDragStarted`), `renderTabs()`, `renderTabContent()` with `Gate`, and `toggleVisibility()`.
- Dependencies/integration: uses `Button`, `ButtonBar`, `Icons`, `classNames`, `ResizeObserver`, and `MithrilEvent`.
- Risks/study: uncontrolled `internalActiveTab` is only updated on click and may go stale if `tabs` changes; height/visibility are partly controlled and partly internal, so consumers need to choose a consistent mode.
