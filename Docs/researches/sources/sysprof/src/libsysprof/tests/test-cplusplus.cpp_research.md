# Research: sources/sysprof/src/libsysprof/tests/test-cplusplus.cpp

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-cplusplus.cpp`
- Tiny C++ linkage/headers compatibility test.
- Important assertion: `sysprof_callgraph_flags_get_type()` is callable from C++, implying public headers are C++-safe.
- Study note: this is ABI/header hygiene, not feature coverage.
