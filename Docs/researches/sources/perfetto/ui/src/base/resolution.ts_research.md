# Research: sources/perfetto/ui/src/base/resolution.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/resolution.ts`
Purpose: compute time-per-pixel resolution rounded down to a power of two. Important symbols: `calculateResolution()`, validation of positive width/duration, `BigintMath.bitFloor`, and `Result<duration>`. Dependencies/integration: depends on `HighPrecisionTimeSpan` duration and result helpers; likely used by sampling/downsampling logic. Risks/study notes: conversion through `Number(dur)` can lose precision for very large spans before flooring back to `bigint`.
