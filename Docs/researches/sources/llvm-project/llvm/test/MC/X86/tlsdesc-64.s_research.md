# Research: sources/llvm-project/llvm/test/MC/X86/tlsdesc-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/tlsdesc-64.s`
Purpose: 64-bit ELF TLS descriptor coverage, including normal `%rax` and high-register `%r16` sequences. Important symbols: relocations `R_X86_64_GOTPC32_TLSDESC`, `R_X86_64_CODE_4_GOTPC32_TLSDESC`, and `R_X86_64_TLSDESC_CALL`. Integration role: validates both classic and extended-register code models for TLSDESC; risk is choosing the wrong GOTPC32 flavor when EVEX/high registers force `CODE_4`.
