# Research: sources/llvm-project/llvm/test/TableGen/generic-tables-return-range.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/generic-tables-return-range.td`
Searchable-table test for duplicate primary keys with range returns. `SysReg` table `List1` sets `PrimaryKeyReturnRange = true`, so lookup by encoding emits `std::equal_range` and returns `iterator_range<const SysReg *>`. It covers multi-hit searchable table generation.
