# Research: sources/perfetto/ui/src/base/high_precision_time_span_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/high_precision_time_span_unittest.ts`
- Purpose: contract tests for high-precision span construction and window operations.
- Important coverage: integer and HP-time factories, midpoint/end, translation, padding, scaling, intersection, fitWithin, min-duration clamp, equality, containment, overlap, and containment-by-bounds.
- Dependencies: `HighPrecisionTime`, `HighPrecisionTimeSpan`, `Time`.
- Integration role: pins down semantics for window math used in trace navigation.
- Risks: helper `hptime()` duplicates subtle negative-fraction normalization logic; no tests for `toTimeSpan`.
- Study notes: non-overlapping intersections must return `ZERO`.
