# Research: sources/perfetto/ui/src/base/high_precision_time_span.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/high_precision_time_span.ts`
- Purpose: immutable span built from `HighPrecisionTime` start plus numeric duration.
- Important symbols: `HighPrecisionTimeSpan`, `ZERO`, factory constructors, `midpoint`, `end`, `translate`, `pad`, `scale`, `intersect`, `fitWithin`, `clampDuration`, containment/overlap checks, `toTimeSpan`.
- Dependencies: `TimeSpan`, `time`, `HighPrecisionTime`.
- Integration role: high-precision viewport/window selection and manipulation.
- Risks: `fromHpTimes` uses `Number(end.sub(start))`, which depends on implicit numeric coercion and looks suspect versus `.toNumber()`. Duration is stored as `number`, so very large or ultra-precise spans can lose precision.
- Study notes: APIs distinguish exact containment from overlap and preserve half-open interval behavior when converted back to `TimeSpan`.
