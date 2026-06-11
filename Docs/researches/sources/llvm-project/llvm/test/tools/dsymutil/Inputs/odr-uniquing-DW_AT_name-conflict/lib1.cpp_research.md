# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib1.cpp

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib1.cpp`
Purpose: source for dsymutil ODR-uniquing tests involving conflicting `DW_AT_name` data. Important symbols: weak `lib1_internal()` instantiates `Foo{}.func<decltype([]{})>()`. Dependencies/integration: paired with identical-looking `lib2.cpp` to create same-named weak entities in different TUs. Risks/study notes: lambda template instantiation is likely the debug-name conflict trigger.
