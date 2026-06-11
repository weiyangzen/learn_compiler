# Research: sources/llvm-project/llvm/test/MC/X86/Relocations/fixup-overflow-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/Relocations/fixup-overflow-32.s`
- Purpose: negative test for 16-bit code fixup overflow diagnostics in 32-bit-targeted assembler mode with `.code16`.
- Important symbols/configuration: Intel syntax, short source with `jmp foo+0x10001` and `jmp foo+0x10002`; `not llvm-mc` expects failure text, specifically “value of 65536 is too large for field of 2 bytes”.
- Integration role and study notes: asserts assembler diagnostics at the boundary, not successful encoding. Useful for understanding LLVM’s field-size overflow reporting in mixed-mode assembly.
