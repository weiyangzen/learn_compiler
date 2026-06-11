# Research: sources/llvm-project/llvm/test/MC/AArch64/cfi.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/cfi.s`
Purpose: basic CFI directive round-trip on AArch64 frame setup/teardown. Important directives are `.cfi_offset`, `.cfi_def_cfa`, and `.cfi_restore` around `stp`/`ldr`; integration is asm printing of DWARF CFI state, with risk around AArch64 register naming (`w29/w30`) in emitted directives.
