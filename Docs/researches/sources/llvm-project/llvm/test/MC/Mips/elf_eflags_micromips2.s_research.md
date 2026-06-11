# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_micromips2.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_micromips2.s`
Companion to the prior test: toggling `.set micromips`/`.set nomicromips` without emitting any microMIPS instruction should leave e_flags unchanged. Purpose is ensuring mode switches alone do not mark the object as microMIPS. Risk is purely directive-state related.
