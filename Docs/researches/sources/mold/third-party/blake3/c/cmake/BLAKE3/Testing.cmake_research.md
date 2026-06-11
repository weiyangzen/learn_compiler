# Research: sources/mold/third-party/blake3/c/cmake/BLAKE3/Testing.cmake

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/cmake/BLAKE3/Testing.cmake`
- Purpose: thin switch that includes CI testing rules only when `BLAKE3_TESTING_CI` is enabled.
- Important configuration: `include(BLAKE3/ContinuousIntegration)` behind one condition.
- Dependencies: depends on the adjacent `ContinuousIntegration.cmake`.
- Integration role: keeps normal builds clean while allowing CI/test-only expansion.
- Risks: none visible beyond the included file’s behavior.
- Study notes: this is purely a dispatch layer.
