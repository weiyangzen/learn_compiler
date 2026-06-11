# Research: sources/perfetto/ui/src/frontend/debug.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/debug.ts`
- Purpose: exposes useful libraries and the app singleton on `window` for debugging.
- Important symbols/config: global declarations for `window.m`, `window.app`, `window.produce`, `window.raf`, `window.z`, and `registerDebugGlobals()`.
- Dependencies/integration: wires Mithril, Immer, the app singleton, RAF scheduler, and Zod into browser devtools.
- Risks/study notes: convenient for interactive debugging, but it deliberately increases global surface area.
