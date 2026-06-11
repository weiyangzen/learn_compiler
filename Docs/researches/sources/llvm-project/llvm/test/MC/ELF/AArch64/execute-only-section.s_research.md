# Research: sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-section.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-section.s`
Purpose: validates execute-only `AXy` section creation, including an empty unique `.text` and a populated `.text` function symbol. Important directives are `.section .text,"axy",@progbits,unique,0`, `.type foo,@function`, and `.cfi_*`; integration is AArch64 ELF section flagging plus symbol placement, with risk around duplicate `.text` sections and zero-sized leader sections.
