# Research: sources/perfetto/src/profiling/memory/system_property_unittest.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/system_property_unittest.cc`
- Purpose: verifies refcounting and cleanup behavior for global and per-process property modes, including failure cases.
- Important symbols/config: `MockSystemProperties`, ordered expectations via `InSequence`, tests for `All`, `Specific`, combined cases, and failed writes.
- Dependencies/integration: gmock override of `SetAndroidProperty`.
- Risks/study notes: tests document the intended external property write sequence precisely, which is useful because the implementation relies on implicit RAII destruction timing.
