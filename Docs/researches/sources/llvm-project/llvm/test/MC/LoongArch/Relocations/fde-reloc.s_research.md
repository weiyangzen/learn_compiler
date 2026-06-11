# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fde-reloc.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fde-reloc.s`
Purpose: confirms `.eh_frame` FDE references use `R_LARCH_32_PCREL` regardless of relaxation mode. Dependencies are `llvm-mc`, `llvm-readobj`, and `.cfi_startproc`/`.cfi_endproc`. Role: narrow regression for unwind relocation form. Study note: it complements `cfi-advance.s` by checking the base FDE relocation rather than CFI deltas.
