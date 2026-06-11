# Research: sources/perfetto/ui/src/widgets/menu.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/menu.ts`
- Purpose: menu primitives plus popup-menu composition and nested submenu support.
- Key symbols: `MenuItemAttrs`, `MenuItem.renderNested()/renderSingle()`, `MenuDivider`, `MenuTitle`, `Menu`, and `PopupMenu`.
- Dependencies/integration: uses `Popup`, `PopupPosition`, `Icon`, `classNames`, `hasChildren`, and `Popup.DISMISS_POPUP_GROUP_CLASS`.
- Risks/study: `MenuItem` defaults `closePopupOnClick` differently for leaf vs nested items; nested menus are recursively built with `PopupMenu`, so popup grouping semantics matter.
