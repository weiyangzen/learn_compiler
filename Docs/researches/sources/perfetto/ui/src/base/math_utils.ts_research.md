# Research: sources/perfetto/ui/src/base/math_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/math_utils.ts`
- Purpose: tiny numeric helper module.
- Important symbols: `clamp`, `floatEqual`, internal `FLOAT_EPSILON = 1e-9`.
- Dependencies: none.
- Integration role: shared low-level math building block, reused by color and likely many other modules.
- Risks: `floatEqual` uses absolute epsilon only, not relative tolerance.
- Study notes: `clamp` is inclusive on both bounds.
