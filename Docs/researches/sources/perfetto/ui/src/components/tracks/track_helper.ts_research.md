# Research: sources/perfetto/ui/src/components/tracks/track_helper.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/tracks/track_helper.ts`
- Purpose: fetch-window helper that decides when to refetch timeline data as view bounds/resolution change.
- Important symbols/config: `TimelineFetcher<Data>` pads requests by one extra visible span on both sides, quantizes to `resolution`, caches `latestTimespan/latestResolution`, and exposes `invalidate()`.
- Dependencies: `BigintMath.quantFloor/quantCeil`, `TimeSpan`, `Time`, global `raf.scheduleCanvasRedraw()`.
- Integration role: stateful bridge between viewport motion and async data retrieval; avoids re-entering fetch work unless bounds/resolution escape cached request coverage.
- Risks: no cancellation or in-flight dedupe beyond serialized caller usage; overlapping `requestData()` calls can race logically. It tracks request coverage, not actual returned data coverage, so misuse of `doFetch()` could desync assumptions.
- Study notes: padding strategy is conservative prefetching for smooth pans; quantization ensures adjacent requests line up with bucket resolution.
