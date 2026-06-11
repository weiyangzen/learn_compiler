# Research: sources/mold/third-party/tbb/test/tbb/test_tbb_header_secondary.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_tbb_header_secondary.cpp`
- Purpose: companion TU for `test_tbb_header.cpp` that recompiles it with `__TBB_TEST_SECONDARY=1` to catch multiple-definition/linkage problems.
- Important symbols/config: defines minimal `CHECK`/`CHECK_MESSAGE`, optionally enables `_CRTDBG_MAP_ALLOC` under MSVC debug, then includes `test_tbb_header.cpp` directly.
- Dependencies: intentionally piggybacks on the primary header test rather than duplicating logic.
- Integration role: validates ODR/link hygiene for the umbrella header and associated inline/static definitions when used across multiple translation units.
- Risks: relies on textual inclusion of another `.cpp`, so structure changes in the primary file can easily break this pattern; provides little semantic coverage beyond linkability.
- Study notes: the key detail is that the secondary TU is meant to be linked with the primary object, not run independently.
