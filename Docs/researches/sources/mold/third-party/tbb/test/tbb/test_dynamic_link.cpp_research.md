# Research: sources/mold/third-party/tbb/test/tbb/test_dynamic_link.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_dynamic_link.cpp`
Purpose: internal test for TBB’s runtime symbol binding helper `dynamic_link`. Important symbols: exported test functions `foo1`/`foo2`, dummy fallbacks, `dynamic_link_descriptor LinkTable`, and `test_dynamic_link(lib_name)`. Dependencies: direct inclusion of `src/tbb/dynamic_link.h` and `src/tbb/dynamic_link.cpp`, config macro `__TBB_DYNAMIC_LOAD_ENABLED`, and utility wrappers for opening libraries and resolving symbols. Integration role: verifies that successful dynamic resolution patches handler pointers to exported implementations and that failed resolution leaves dummy handlers intact; on non-Windows it also checks the executable exports symbols (`-rdynamic` expectation). Risks/study notes: highly platform/toolchain-sensitive because it depends on executable symbol export behavior and directly compiles internal implementation into the test.
