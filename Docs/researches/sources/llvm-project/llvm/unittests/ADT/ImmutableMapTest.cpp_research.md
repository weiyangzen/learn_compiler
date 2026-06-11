# Research: sources/llvm-project/llvm/unittests/ADT/ImmutableMapTest.cpp

Source group: `group-007222-59f8c9ff1faa`
Grouped report: `Docs/researches/groups/group-007222-59f8c9ff1faa_research.md`

## `sources/llvm-project/llvm/unittests/ADT/ImmutableMapTest.cpp`
- Purpose: checks basic persistent map and map-ref behavior.
- Important symbols: `ImmutableMap<int,int>::Factory`, `ImmutableMapRef<int,int>::FactoryTy`, `getEmptyMap`, `add`, `lookup`, `getMaxElement`, `getHeight`.
- Dependencies/integration: contrasts owning factory-based `ImmutableMap` with factory-referenced `ImmutableMapRef`; includes a minimal “map of map refs” smoke test.
- Risks/study notes: coverage is narrow compared with ImmutableList/Set; no removal or iterator-order stress beyond small trees is visible here.
