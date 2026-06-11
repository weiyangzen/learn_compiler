# Research: sources/perfetto/ui/src/widgets/drawer_panel.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/drawer_panel.scss`
- Purpose: layout/styling for a bottom drawer panel with draggable handle, tab strip, and active-tab visuals.
- Key symbols/config: `.pf-drawer-panel__main|__handle|__tabs|__tab|__drawer`, active class `pf-drawer-panel__tab--active`, and row-resize cursor/touch-action settings.
- Dependencies/integration: class names map directly to `DrawerPanel`/`Tab` output.
- Risks/study: handle/tab hit areas are intertwined; styles assume tabs are rendered inside the handle and overlap drawer borders.
