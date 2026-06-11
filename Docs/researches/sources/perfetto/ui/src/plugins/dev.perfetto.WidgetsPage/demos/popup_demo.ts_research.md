# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/popup_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/popup_demo.ts`
- Purpose: demonstrates `Popup` positioning/options, controlled mode, and nested popup usage.
- Important symbols/config: `renderPopup()`, `PopupPosition`, `closeOnEscape`, `closeOnOutsideClick`, `isContextMenu`, `positionAtCursor`, controlled `isOpen`.
- Dependencies/integration: `Popup`, `Button`, `ButtonBar`, `PopupMenu`, `MenuItem`, `Anchor`, showcase/doc helpers.
- Risks/study notes: controlled demo disables the trigger and uses only external `isOpen`; nested popup demo is useful for portal/focus-stack behavior.
