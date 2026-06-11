# Research: sources/llvm-project/llvm/test/MC/CSKY/attribute.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/attribute.s`
Purpose: checks `.csky_attribute` pretty-printing for named CSKY ABI/ISA attributes. Important config is a mix of string and numeric attributes such as `CSKY_ARCH_NAME`, `CSKY_ISA_FLAGS`, `CSKY_FPU_*`; integration is asm parser/streamer support for vendor attributes.
