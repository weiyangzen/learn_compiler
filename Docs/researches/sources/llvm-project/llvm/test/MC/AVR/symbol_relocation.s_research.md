# Research: sources/llvm-project/llvm/test/MC/AVR/symbol_relocation.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/symbol_relocation.s`
Checks that `gs(foo)` stored in a global symbol becomes `R_AVR_16_PM`, documenting that program-memory symbol addresses use PM relocation flavor. Integration role is symbol/relocation semantics rather than instruction encoding.
