# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/rpolygon.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/rpolygon.hpp`
Purpose: rectangle-polygon primitive plus container typedefs and overlap logic. Important symbols: `RPolygon` with geometry/color/drawing helpers, global `rAlloc` scalable allocator, runtime `gMBehavior`, `RPolygon_flagged`, `Polygon_map_t`, `concurrent_Polygon_map_t`, `ETS_Polygon_map_t`, and inline `PolygonsOverlap`. Dependencies/integration: foundational type for all polygon-overlay code; uses oneTBB allocators and containers plus GUI drawing hooks. Risks/study notes: despite `gMBehavior`, visible code always uses container allocators rather than switching allocation paths here; constructor leaves colors uninitialized if passed negative defaults; drawing is coupled directly into geometry mutation.
