# Research: sources/perfetto/ui/src/public/tab.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/tab.ts`
- Purpose: public tab system contracts.
- Important symbols: `TabManager`, `Tab`, `TabDescriptor`, `addDefaultTab`, `isEphemeral`.
- Integration role: plugins register side-by-side content panes with URIs and titles.
- Risk/study note: tab URIs are the stable addressing key; collisions would be problematic.
