# Research: sources/perfetto/ui/src/frontend/idle_detector.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/idle_detector.ts`
- Purpose: test-facing quiescence detector exposed as `window.waitForPerfettoIdle()`, polling via `requestIdleCallback` until frontend/network/render/animation activity stops.
- Key symbols: `IdleDetector`, `IDLE_HYSTERESIS_MS`, `TIMEOUT_MS`, `idleIndicators()`; indicators include trace loading, engine pending requests, RAF redraws, app/frontend task trackers, running finite animations, progress bar DOM, and omnibox message mode DOM.
- Dependencies/integration: reads `AppImpl.instance`, `raf.hasPendingRedraws`, legacy frontend `taskTracker`, and DOM animation/query selectors; wired from `frontend/index.ts`.
- Risks/study notes: `deadline` and deferred `promise` are created at instance construction, not per `waitForPerfettoIdle()` call, so reusing an instance would carry stale timeout/promise state; success depends on UI CSS class conventions and `requestIdleCallback` availability.
