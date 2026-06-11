# Research: sources/llvm-project/llvm/test/TableGen/ConstraintChecking1.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking1.td`
Purpose: checks rejection of an unrecognized constraint operator (`~`). It instantiates `Foo` with `"$dest1 ~ $src2"`. Role: locks in the diagnostic text for unknown constraint syntax.
