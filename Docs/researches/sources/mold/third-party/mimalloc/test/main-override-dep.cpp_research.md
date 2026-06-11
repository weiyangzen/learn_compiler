# Research: sources/mold/third-party/mimalloc/test/main-override-dep.cpp

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/main-override-dep.cpp`
Purpose: a DLL-side allocation test for issue `#981`, verifying that code compiled independently of mimalloc still has its `new[]/delete[]` traffic overridden correctly at runtime.

Important symbols/configuration: `TestAllocInDll::GetString()` allocates `char[128]`, fills it manually, converts to `std::string`, then deletes the array.

Dependencies/integration: paired with `main-override-dep.h` and intended to be imported by a separate override test project.

Risks/study notes: depends on C runtime functions `memset`/`memcpy` being available through transitive includes; small but useful cross-module override smoke test.
