# Research: sources/perfetto/ui/src/test/zoom.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/zoom.test.ts`
- Purpose: Simple visual regression for browser CSS zoom handling.
- Important symbols/config: Sets `document.body.style.zoom` to `2.0` and `0.5`, then screenshots.
- Dependencies/integration/risk: Tiny test, but useful for layout regressions under zoom; note the `page.evaluate(...)` calls are not awaited.
