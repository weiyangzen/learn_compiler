# Research: sources/llvm-project/llvm/test/MC/Mips/insn-directive.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/insn-directive.s`
Tests `.insn` behavior in normal and microMIPS modes, for symbols typed as both functions and objects. Important checks are `Other (0x80)` on symbols assembled in microMIPS mode, and that `.insn` clears saved labels so `foo` is not implicitly marked microMIPS even though following data resembles an instruction. Integration role is label-state management and symbol ISA tagging around raw-instruction/data emission.
