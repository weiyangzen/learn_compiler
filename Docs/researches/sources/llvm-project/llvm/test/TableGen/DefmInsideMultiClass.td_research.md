# Research: sources/llvm-project/llvm/test/TableGen/DefmInsideMultiClass.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DefmInsideMultiClass.td`
Purpose: verifies nested `defm` expansion inside multiclasses. `basic_s` and `basic_p` each instantiate `basic_r`, and `defm ADD` / `SUB` multiply that structure. Role: checks name generation and expansion count. Study note: the `CHECK-NOT` prevents duplicate unexpected expansions.
