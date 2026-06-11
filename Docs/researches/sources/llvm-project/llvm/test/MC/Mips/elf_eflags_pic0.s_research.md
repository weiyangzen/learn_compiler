# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_pic0.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_pic0.s`
Checks that `.abicalls` followed by `.option pic0` yields non-PIC-style flags (`0x50001004`). This is a policy regression test for explicit PIC mode override. Study note: it ensures `.option pic0` can cancel the `.abicalls` default.
