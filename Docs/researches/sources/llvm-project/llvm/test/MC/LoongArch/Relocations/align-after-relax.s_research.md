# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/align-after-relax.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/align-after-relax.s`
Purpose: ensures `R_LARCH_ALIGN` is emitted only after a linker-relaxable instruction when `+relax` is enabled. Important symbols are the three `call36 f` sites and the mix of normal/`norelax` regions. Role: protects the assembler’s conservative alignment-relocation policy so linker shrinkage does not break alignment assumptions. Risk/study note: the distinction between “before first relaxable instruction” and “after one has appeared” is the core rule.
