# Research: sources/llvm-project/llvm/test/MC/X86/tlsdesc-x32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/tlsdesc-x32.s`
Purpose: x32 ABI TLS descriptor coverage, showing 32-bit register use inside x86_64 mode and the resulting mixed prefixes (`40` REX, `67` addr-size). Important symbols: `lea a@tlsdesc(%rip), %eax`, `call *a@tlscall(%eax)`, and follow-up non-TLS `lea 0x1234(%rip), %eax`. Integration role: validates x32-specific register/addressing conventions; risk is treating x32 like pure x86_64 or pure i386.
