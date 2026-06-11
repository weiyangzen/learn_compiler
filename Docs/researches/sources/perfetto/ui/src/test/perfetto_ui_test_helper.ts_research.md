# Research: sources/perfetto/ui/src/test/perfetto_ui_test_helper.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/perfetto_ui_test_helper.ts`
- Purpose: Shared Playwright utility layer for Perfetto UI tests, encapsulating navigation, trace upload, idle waiting, track interactions, command execution, and screenshots.
- Important symbols/config: `navigate`, `openTraceFile`, `waitForPerfettoIdle`, `waitForIdleAndScreenshot`, `toggleTrackGroup`, `locateTrack`, `runCommand`, `searchSlice`, `getTestTracePath`; imports UI-facing types `IdleDetectorWindow` and `AppImpl`; injects testing CSS to reduce platform rendering variance.
- Dependencies/integration/risk: Central test abstraction over DOM selectors, global `self.app`, and `window.waitForPerfettoIdle`; changes here affect nearly every UI test. Study `getTestTracePath` cwd logic and screenshot masking/locator behavior first when debugging flakes.
