# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-addsubimm.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-addsubimm.s`
Purpose: verifies ELF relocations for `add` immediate forms using `#:lo12:` including shifted form. Key relocation is `R_AARCH64_ADD_ABS_LO12_NC`; integration is add-immediate fixup selection, with risk that `lsl #12` produces a distinct or broken relocation path.
