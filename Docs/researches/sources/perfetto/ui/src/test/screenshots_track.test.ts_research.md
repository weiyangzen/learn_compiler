# Research: sources/perfetto/ui/src/test/screenshots_track.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/screenshots_track.test.ts`
- Purpose: Verifies screenshot-track hover preview tooltip contains an image and renders stably.
- Important symbols/config: Locates `Screenshots` track, computes bounding box, moves mouse to track center, waits for `.pf-cursor-tooltip img`, then asserts screenshot on the tooltip locator.
- Dependencies/integration/risk: Specifically tests hover-driven preview behavior; susceptible to tooltip timing, hover hitbox changes, and null `boundingBox()` paths.
