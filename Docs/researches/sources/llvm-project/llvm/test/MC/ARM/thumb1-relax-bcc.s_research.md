# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-bcc.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-bcc.s`
Purpose: covers conditional Thumb1 branch relaxation on Mach-O vs ELF. Mach-O must reject the relocation, while ELF upgrades to `bne.w` and emits `R_ARM_THM_JUMP19`. Risk: this depends on object-format-specific relocation capabilities and exact disassembly text from `llvm-objdump`.
