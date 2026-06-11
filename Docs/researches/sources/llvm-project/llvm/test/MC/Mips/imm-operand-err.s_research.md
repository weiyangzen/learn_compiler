# Research: sources/llvm-project/llvm/test/MC/Mips/imm-operand-err.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/imm-operand-err.s`
Diagnostic test for using relocatable expressions where plain immediates are required. `ori` and `addiu` with `start` or `(start - .)` should report `unsupported relocation type` rather than generic parse errors. Integration role is error quality around immediate-vs-reloc expression misuse.
