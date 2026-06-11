# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/cardstack_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/cardstack_demo.ts`
- Purpose: shows `CardStack` arranging multiple `Card` children with shared-edge styling in vertical or horizontal mode.
- Important symbols/config: `cardStack()`, `direction` enum (`vertical`/`horizontal`), `interactive`.
- Dependencies/integration: depends on `Card`, `CardStack`, `Switch`, and showcase utilities.
- Risks/study notes: good for testing border merging across sibling cards; uses identical child content, so layout behavior is the main point.
