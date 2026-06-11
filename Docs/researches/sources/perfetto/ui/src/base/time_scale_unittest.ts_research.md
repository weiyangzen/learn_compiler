# Research: sources/perfetto/ui/src/base/time_scale_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/time_scale_unittest.ts`
Purpose: checks bidirectional mapping between pixels, times, durations, and high-precision spans. Important coverage: out-of-range extrapolation, fractional duration per pixel, and span conversions. Study note: tests assume deterministic arithmetic from a simple 100-time-unit over 800-pixel scale.
