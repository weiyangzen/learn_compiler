# Research: sources/llvm-project/llvm/test/TableGen/ClassInstanceValue.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/ClassInstanceValue.td`
Purpose: validates that values from class-valued parameters are fully resolved through nested fields. `Struct<i>` computes `I` and `J`, `Class<Struct s>` reads `s.J`, and `defm` instantiates through a multiclass. Role: protects constant evaluation across class instances. Risk/study note: the `CHECK-NOT` prevents leaking unresolved expressions like `!shl(I, 1)`.
