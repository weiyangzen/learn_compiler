# Research: sources/perfetto/ui/src/base/high_precision_time.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/high_precision_time.ts`
- Purpose: immutable mixed bigint-plus-fraction time value for precision beyond JS numbers.
- Important symbols: `HighPrecisionTime`, `RoundMode`, `ZERO`, `toTime`, `toNumber`, arithmetic/comparison helpers, `abs`, `toString`.
- Dependencies: `assertUnreachable`, `Time`, and branded `time` type.
- Integration role: precise timeline/window math where integral trace times must remain exact but fractional zoom math is needed.
- Risks: fractional precision is still IEEE double; `toNumber()` can lose precision for large integrals. `gte()` ignores fractional part when integrals are equal, by design. `abs()` relies on constructor normalization for negative values.
- Study notes: invariant is `0 <= fractional < 1`, enforced by constructor normalization.
