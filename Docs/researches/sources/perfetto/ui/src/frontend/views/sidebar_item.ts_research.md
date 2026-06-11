# Research: sources/perfetto/ui/src/frontend/views/sidebar_item.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/sidebar_item.ts`
- Purpose: renders a single sidebar link/button item, resolving dynamic fields, command-backed items, disabled reasons, spinners for async actions, and active-page highlighting.
- Key symbols: `SidebarItem`, `pageMatchesHref()`, `valueOrCallback()`, `wrapClickHandler()`.
- Dependencies/integration: command manager lookup from app or trace, router parsing, icons/spinner, sidebar item CSS.
- Risks/study notes: async spinner logic checks `pending` after invoking the action, so a second click can still call the action once before the guard matters; active-page matching intentionally ignores external URLs even if fragments match.
