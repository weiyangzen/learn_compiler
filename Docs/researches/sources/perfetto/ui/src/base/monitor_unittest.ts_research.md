# Research: sources/perfetto/ui/src/base/monitor_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/monitor_unittest.ts`
- Purpose: verifies callback firing only on detected state transitions.
- Important coverage: initial change detection, stable-state suppression, changed reducer output retriggering.
- Dependencies: `Monitor`.
- Integration role: confirms the helper’s intended immutable-state usage pattern.
- Risks: only single-reducer case is tested.
- Study notes: test implicitly documents the “first call counts as changed” behavior.
