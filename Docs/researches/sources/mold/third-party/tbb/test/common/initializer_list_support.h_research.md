# Research: sources/mold/third-party/tbb/test/common/initializer_list_support.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/initializer_list_support.h`
Generic test helpers for containers that should support `std::initializer_list`. Core entry points are `test_ctor`, `test_assignment_operator`, optional strategy structs (`SkippedTest`, `TestAssignMethod`, `TestInsertMethod`), and `test_initializer_list_support*` wrappers. It depends only on standard containers/type traits plus doctest macros from `config.h`; study note: it intentionally separates “assign” and “special” operations so tests can opt out for container APIs that do not provide all initializer-list overloads.
