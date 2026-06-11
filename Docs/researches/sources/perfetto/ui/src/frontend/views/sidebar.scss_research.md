# Research: sources/perfetto/ui/src/frontend/views/sidebar.scss

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/sidebar.scss`
- Purpose: full sidebar visual system including header, content sections, menu items, footer badges, hide/show animation, and hiring banner.
- Key symbols/config: `.pf-sidebar`, `.pf-sidebar--hidden`, `.pf-sidebar__section--expanded`, `.pf-sidebar__footer`, debug badge color modifiers, branding/channel badges.
- Dependencies/integration: paired with `Sidebar`, `SidebarSection`, `SidebarItem`, footer badges, and asset/theme variables.
- Risks/study notes: sidebar visibility animation depends on fixed `--sidebar-width`; some behavior uses modern selectors like `:has(...)`.
