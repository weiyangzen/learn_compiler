# Research: sources/llvm-project/llvm/test/MC/AsmParser/unmatched-if-macro.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/unmatched-if-macro.s`
Ensures unmatched `.if/.else` inside an active macro reports against the instantiation stack rather than crashing. Integration role is conditional-state tracking during macro expansion.
