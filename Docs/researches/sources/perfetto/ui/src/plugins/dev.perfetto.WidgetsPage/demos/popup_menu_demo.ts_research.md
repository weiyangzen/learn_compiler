# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/popup_menu_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/popup_menu_demo.ts`
- Purpose: shows `PopupMenu` as a triggerable menu overlay with positioning/context-menu options.
- Important symbols/config: `popupMenuDemo()`, `popupPosition`, `isContextMenu`, `positionAtCursor`, right icon `Icons.ContextMenu`.
- Dependencies/integration: `PopupMenu`, `Button`, nested `MenuItem`s, `MenuDivider`, `PopupPosition`.
- Risks/study notes: structurally similar to `menu_demo`, but the integration point here is popup anchoring and trigger behavior.
