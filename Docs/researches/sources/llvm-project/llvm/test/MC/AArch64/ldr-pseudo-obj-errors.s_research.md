# Research: sources/llvm-project/llvm/test/MC/AArch64/ldr-pseudo-obj-errors.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/ldr-pseudo-obj-errors.s`
Purpose: object-layout-time error for `ldr =imm` when the constant pool lands out of literal range. It uses large `.space` to force a `fixup value out of range`; integration is late constant-pool placement checking.
