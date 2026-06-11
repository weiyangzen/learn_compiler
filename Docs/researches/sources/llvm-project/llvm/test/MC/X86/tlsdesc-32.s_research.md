# Research: sources/llvm-project/llvm/test/MC/X86/tlsdesc-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/tlsdesc-32.s`
Purpose: verifies 32-bit ELF TLS descriptor sequence assembly and relocation emission: `@tlsdesc` on `leal`, `@tlscall` on indirect `call`, then `%gs:0` add. Important symbols: TLS undefined symbol `a`, relocations `R_386_TLS_GOTDESC` and `R_386_TLS_DESC_CALL`. Integration role: TLS lowering correctness at MC level; risk is wrong relocation kinds or symbol typing not marked TLS.
