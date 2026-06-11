# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/recent_graphs_unittest.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/recent_graphs_unittest.ts`
- Purpose: verifies recent-graph storage semantics, especially working-slot behavior, localStorage persistence, starring, renaming, and trimming.
- Important coverage:
  `finalizeCurrentGraph()` no-op and rollover cases;
  `getCurrentJson()` skipping empty working slots;
  `setStarred`, `rename`, `getJson`, `remove`, `clear`, `generateName`;
  persistence side effects into `recentExploreGraphs`.
- Dependencies: real `window.localStorage`, singleton `recentGraphsStorage`, test helper `createEntry`.
- Integration role: acts as executable documentation for the hidden index-0 working slot and max-items policy.
- Risks/gaps:
  tests mutate singleton fields like `maxItems`; cleanup is manual per test.
  load-time schema validation and corrupted JSON handling are not directly tested.
  UI components (`RecentGraphCard`, `RecentGraphsSection`) are not covered.
- Study notes: tests treat index `0` as ordinary data in some cases; consumers need to remember that UI semantics skip it even though storage methods do not.
