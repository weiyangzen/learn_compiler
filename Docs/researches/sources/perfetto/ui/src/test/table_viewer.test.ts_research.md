# Research: sources/perfetto/ui/src/test/table_viewer.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/table_viewer.test.ts`
- Purpose: Comprehensive UI coverage for table viewer operations: sorting, hiding columns, filtering, adding argument columns, and “go to” actions across slice/sched/thread_state/process/thread tables.
- Important symbols/config: Helper functions `locateHeaderCells`, `locateDataCells`, `clickColumnContextMenu`, `clickCellContextMenu`; uses `pth.runCommand('org.chromium.ShowTable.*')`.
- Dependencies/integration/risk: Heavily coupled to accessible roles, menu labels, and drawer content. Good study file for table viewer UX, but fragile because small menu text or column-name changes will break many assertions/screenshots.
