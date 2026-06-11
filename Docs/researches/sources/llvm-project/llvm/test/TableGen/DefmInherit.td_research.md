# Research: sources/llvm-project/llvm/test/TableGen/DefmInherit.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DefmInherit.td`
Purpose: tests `defm` inheritance and `let` scoping across multiclass instantiations. `t` and `s` define members with overridden `bar`; outer `let zing = 4 in defm BAZ ...` checks inherited field injection. Role: documents how multiclass-generated defs pick up enclosing `let` values. Study note: the repeated `zing = 4` checks ensure scope is limited to the intended `defm`.
