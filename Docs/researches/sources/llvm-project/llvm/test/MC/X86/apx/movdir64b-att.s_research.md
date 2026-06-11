# Research: sources/llvm-project/llvm/test/MC/X86/apx/movdir64b-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/movdir64b-att.s`
Tests `movdir64b` with both 32-bit addressed memory (`0x67` prefix) and 64-bit addressed memory, plus APX extended registers, and rejects i386. It integrates as a compact address-size and extended-register regression; risk is only four positive cases and no diagnostic specificity beyond count.
