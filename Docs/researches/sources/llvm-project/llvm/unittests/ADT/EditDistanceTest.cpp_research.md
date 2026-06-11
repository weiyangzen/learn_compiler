# Research: sources/llvm-project/llvm/unittests/ADT/EditDistanceTest.cpp

Source group: `group-007222-59f8c9ff1faa`
Grouped report: `Docs/researches/groups/group-007222-59f8c9ff1faa_research.md`

## `sources/llvm-project/llvm/unittests/ADT/EditDistanceTest.cpp`
- Purpose: verifies short-circuit behavior of `ComputeMappedEditDistance`.
- Important symbols: `Result { NumMaps, EditDist }`; helper `editDistanceAndMaps` counts mapper invocations via a lambda passed as `TrackMaps`.
- Dependencies/integration: exercises `llvm::ComputeMappedEditDistance` from `edit_distance.h` using `ArrayRef` views over `StringRef` storage.
- Risks/study notes: the test distinguishes “exact distance computed” from “stopped early with capped result”; notable contract is that when max distance is too small, mapping callback must not run.
