# Research: sources/llvm-project/llvm/test/MC/Mips/j-macro-insn.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/j-macro-insn.s`
Verifies that `j foo` remains a true `J`/`J_MM` in static mode but becomes a branch macro (`BEQ`/`BEQ_MM`) under `-position-independent`. The companion explicit `b foo` is present to compare emitted MCInst kinds. Integration role is macro selection based on PIC mode.
