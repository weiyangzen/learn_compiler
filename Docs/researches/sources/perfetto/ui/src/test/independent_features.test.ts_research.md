# Research: sources/perfetto/ui/src/test/independent_features.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/independent_features.test.ts`
- Purpose: Playwright screenshot regressions for two unrelated UI behaviors: debuggable app chip rendering and trace error notification display.
- Important symbols/config: `test.describe.configure({mode: 'parallel'})`; `PerfettoTestHelper.openTraceFile`, `locateTrack`, `toggleTrackGroup`, `waitForIdleAndScreenshot`; relies on CSS selectors like `.pf-timeline-page__timeline`.
- Dependencies/integration/risk: Depends on trace fixtures and helper-driven idle detection; screenshots are sensitive to DOM/class changes, fixed clip coordinates, and exact track labels.
