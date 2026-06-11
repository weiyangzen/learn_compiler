# Research: sources/llvm-project/llvm/test/TableGen/self-reference-typeerror.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/self-reference-typeerror.td`
Purpose: negative test for direct self-reference used as a typed template argument before the superclass relationship exists. `class Cl<Cl rec>` and `def Rec0 : Cl<Rec0>;` trigger a template-argument value/type error rather than recursive resolution. Risks/study notes: demonstrates that plain self names and `!cast` have materially different timing semantics.
