# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_nanlegacy.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_nanlegacy.s`
Tests override semantics for NaN directives: `.nan 2008` followed by `.nan legacy` should clear the NAN2008 flag while still printing both directives in assembly output. Purpose is state-machine correctness for late directive overrides. Risk is small but important for assembler compatibility with GAS.
