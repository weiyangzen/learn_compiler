# Research: sources/llvm-project/llvm/unittests/ADT/ImmutableListTest.cpp

Source group: `group-007222-59f8c9ff1faa`
Grouped report: `Docs/researches/groups/group-007222-59f8c9ff1faa_research.md`

## `sources/llvm-project/llvm/unittests/ADT/ImmutableListTest.cpp`
- Purpose: validates persistent cons-list behavior, iterator traversal, equality, tail sharing, and reference-element support.
- Important symbols: `Wrapper<T>` as `FoldingSetNode`, `ImmutableList<T>::Factory`, `getEmptyList`, `add`, `create`, `emplace`; `concat` helper for char lists.
- Dependencies/integration: implementation identity/equality relies on FoldingSet-style profiling of wrapper values; includes test for storing `const Unmodifiable&`.
- Risks/study notes: important distinction between pointer-equality (`==`) and structural equality (`isEqual`); tail sharing is visible and central to how persistence is represented.
