# Research: sources/perfetto/ui/src/base/bigint_math.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/bigint_math.ts`
- Purpose: bigint-oriented math helper class for powers of two, quantization, extrema, popcount, ratios, and clamping.
- Important symbols/config: static constants `INT64_MAX` and `INT64_MIN`; utilities `bitCeil`, `bitFloor`, `log2`, `quant`, `quantFloor`, `quantCeil`, `max`, `min`, `popcount`, `ratio`, `abs`, and `clamp`.
- Dependencies/integration: no imports; this is a pure computation helper for code that cannot safely stay in `number` space.
- Risks/study notes: `ratio()` converts bigints to JS `Number`, so it can lose precision for large values; `popcount()` rejects negatives; `bitFloor()` and `bitCeil()` treat non-positive inputs specially, while `log2()` has no explicit non-positive guard and will return `0` for such inputs via loop behavior.
