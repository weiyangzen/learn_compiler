# Research: sources/llvm-project/llvm/test/MC/Hexagon/lcomm.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/lcomm.s`
Object/symbol-table test for `.lcomm` placement into size-specific small BSS sections `.sbss.{1,2,4,8}`. Important configuration is `llvm-objdump -t`, four `.lcomm` directives, and later `##dst*@PCREL` references that force symbol materialization; it depends on ELF section selection logic. Risk is target-specific section naming churn; study it as a linker-facing storage/layout test, not an instruction test.
