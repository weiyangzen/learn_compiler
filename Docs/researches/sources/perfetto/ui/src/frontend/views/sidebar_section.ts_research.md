# Research: sources/perfetto/ui/src/frontend/views/sidebar_section.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/sidebar_section.ts`
- Purpose: collapsible grouping of sidebar menu items with optional leading content.
- Key symbols: `SidebarSection`, `expanded` state, sort by `sortOrder`.
- Dependencies/integration: uses `SidebarItem`, section title/summary from public sidebar metadata.
- Risks/study notes: collapse state is local component memory only; expansion initializes lazily from `defaultCollapsed`.
