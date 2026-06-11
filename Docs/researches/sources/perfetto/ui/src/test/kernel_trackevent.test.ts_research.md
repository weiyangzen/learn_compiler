# Research: sources/perfetto/ui/src/test/kernel_trackevent.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/kernel_trackevent.test.ts`
- Purpose: Ensures kernel track event traces expose CPU-, kernel-, process-, and thread-scoped track groups correctly.
- Important symbols/config: Serial suite; nested use of `locateTrack` with parent locator to open `Kernel/Kernel track events`.
- Dependencies/integration/risk: Exercises hierarchical track expansion logic in the UI; brittle to label/path renames and grouping changes in track construction.
