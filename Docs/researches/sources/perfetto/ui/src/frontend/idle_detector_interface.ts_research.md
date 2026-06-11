# Research: sources/perfetto/ui/src/frontend/idle_detector_interface.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/idle_detector_interface.ts`
- Purpose: narrow typing for the global test hook on `window`.
- Key symbols: `IdleDetectorWindow.waitForPerfettoIdle(minIdleMs?) => Promise<void>`.
- Dependencies/integration: consumed by `frontend/index.ts` when attaching the detector to `window`.
- Risks/study notes: interface only types the global contract; no runtime guard or namespace isolation.
