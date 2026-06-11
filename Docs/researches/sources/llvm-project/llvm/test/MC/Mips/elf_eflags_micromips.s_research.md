# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_micromips.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_micromips.s`
Tests that actual emitted microMIPS code causes the microMIPS e_flags bit to be set, while enabling `+micromips` with empty input does not. Important symbol/config is `.set micromips` plus a real `nop` under label `f`; checks compare `0x52001004` vs `0x50001004`. Study note: this distinguishes effective code emission from command-line capability.
