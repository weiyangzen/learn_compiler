# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/GCNRegPressureTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/GCNRegPressureTest.cpp`
- Purpose: checks `GCNDownwardRPTracker` behavior when traversing blocks containing only debug instructions or ending on debug values.
- Important symbols/config: `GCNRegPressureTest` uses `CodeGenTestBase`; MIR snippets are parsed, `LiveIntervals` computed, and register-pressure trackers advanced/reset with and without explicit live-in sets.
- Dependencies/integration: exercises interaction among MIR parser, live intervals, pressure tracking, and debug-only instruction handling.
- Risks/study notes: core invariant is that failure to reset on all-debug ranges should preserve live-in pressure and not mis-advance internal iterators.
