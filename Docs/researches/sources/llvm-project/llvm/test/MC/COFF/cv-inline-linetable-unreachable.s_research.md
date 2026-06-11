# Research: sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable-unreachable.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable-unreachable.s`
Checks inline line-table generation when the only inlined code appears after function prologue setup and before normal function end. Integration role is CodeView inline range calculation in unusual control-flow layouts.
