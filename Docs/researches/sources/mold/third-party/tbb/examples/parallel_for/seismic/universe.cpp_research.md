# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/universe.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/universe.cpp`
Purpose: core seismic-wave simulation and rendering update implementation, with serial and `parallel_for` versions. Important symbols: `InitializeUniverse` populates materials/coefficient fields and color map; `UpdatePulse`; nested `Rectangle`; `UpdateStress` and `UpdateVelocity`; `UpdateStressBody`/`UpdateVelocityBody`; `ParallelUpdateUniverse` uses static `affinity_partitioner`. Dependencies/integration: relies on oneTBB `blocked_range`, `parallel_for`, and shared `video` drawing APIs. Risks/study notes: arrays are intentionally padded for cache behavior; parallel decomposition is row-based and writes disjoint regions, so it is straightforward; the physics constants are demonstrative, not calibrated.
