# Research: sources/perfetto/ui/src/widgets/menu.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/menu.scss`
- Purpose: styling for menus, dividers, titles, items, and popup-menu padding behavior.
- Key symbols/config: `.pf-menu`, `.pf-menu-item`, left/right icon slots, active/disabled states, and divider cleanup selectors.
- Dependencies/integration: class names match `Menu`, `MenuItem`, `MenuDivider`, `MenuTitle`, and `PopupMenu`.
- Risks/study: divider suppression relies on advanced selectors like `:has`, which assume browser support consistent with the target UI environment.
