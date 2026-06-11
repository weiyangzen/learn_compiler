# Research: sources/llvm-project/llvm/test/MC/ARM/fixup-pcrel9.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fixup-pcrel9.s`
Purpose: checks endian-sensitive encoding of a `vldr.16` PC-relative 9-bit fixup. Important configuration is big-endian `armebv8.2a-eabi` vs little-endian `armv8.2a-eabi`, with `.fpu crypto-neon-fp-armv8` and `.arch_extension fp16`; local constant `.LCPI0_0` supplies the literal. Integration role is backend byte layout for FP16 literal loads; study note: the test isolates section bytes rather than mnemonic text to catch endianness regressions.
