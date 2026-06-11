# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_nan2008.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_nan2008.s`
Directive test for `.nan 2008`. It verifies both object header flags (`0x50001404`) and assembly round-trip printing of `.nan 2008`. Integration role is ensuring NaN-mode state affects both emitted metadata and textual streamer output.
