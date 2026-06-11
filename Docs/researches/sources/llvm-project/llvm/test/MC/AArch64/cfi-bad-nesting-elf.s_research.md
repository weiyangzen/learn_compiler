# Research: sources/llvm-project/llvm/test/MC/AArch64/cfi-bad-nesting-elf.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/cfi-bad-nesting-elf.s`
Purpose: ensures the Darwin-only CFI nesting diagnostic does not fire on ELF or GNU COFF. It uses the same structural pattern as the Darwin test but expects no error, integrating with target-object-format conditionals; study note is platform-specific policy separation.
