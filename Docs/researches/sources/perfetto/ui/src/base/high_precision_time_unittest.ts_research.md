# Research: sources/perfetto/ui/src/base/high_precision_time_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/high_precision_time_unittest.ts`
- Purpose: behavioral specification for `HighPrecisionTime`.
- Important coverage: normalization for positive/negative fractional overflow, exact large bigint handling, arithmetic, comparisons, clamping, rounding modes, stringification, absolute value.
- Dependencies: `Time`, `time`, `HighPrecisionTime`.
- Integration role: defines correctness envelope for mixed-precision time arithmetic.
- Risks: duplicate test name `'addTime'` is used for a subtraction case; purely cosmetic but confusing.
- Study notes: helper `mkTime('-0.7')` encodes the normalized negative representation expected by the class.
