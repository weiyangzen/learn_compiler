# Research: sources/perfetto/ui/src/frontend/animation.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/animation.ts`
- Purpose: tiny animation wrapper on top of the app RAF scheduler.
- Important symbols/config: `Animation.start(durationMs)`, `stop()`, `startTimeMs`, and private `onAnimationFrame`.
- Dependencies/integration: used by keyboard navigation; delegates frame registration to `raf.startAnimation/stopAnimation`.
- Risks/study notes: `start()` extends an existing animation by moving `endMs`; it does not restart from zero. Completion simply stops scheduling and does not emit a final step at exactly `endMs`.
