# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/muh.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/muh.s`
Purpose: covers high-half multiplication `xvmuh.*` and unsigned variants `xvmuh.*u`. Role: protects multiply-high opcode selection across lane widths. Study note: this is a common source of signed/unsigned mnemonic confusion, so explicit unsigned cases matter.
