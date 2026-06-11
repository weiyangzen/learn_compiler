# Research: sources/perfetto/ui/src/test/wattson.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/wattson.test.ts`
- Purpose: Exercises Wattson-specific aggregation UI for selected regions, including by-thread and by-process aggregation actions.
- Important symbols/config: Uses fixed clip region `SCREEN_CLIP`, area selection by mouse drag, `assertExists(await cpuEstimate.boundingBox())`, and button labels `Wattson by thread` / `Wattson by process`.
- Dependencies/integration/risk: Integrates selection mechanics with Wattson analysis widgets; potentially flaky because region selection coordinates and lower-half clipping are intentionally compensating for non-deterministic upper ruler rendering.
