# Research: sources/llvm-project/llvm/test/MC/X86/macho-reloc-errors-x86.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/macho-reloc-errors-x86.s`
Purpose: negative Mach-O relocation test for 32-bit Darwin, covering undefined symbols in subtraction expressions and oversized scattered relocation addresses. Important symbols: `thing`, `thing2`, `defined`, `later`, plus a large `.space 0x1000000` to force `r_address` overflow. Integration role: validates Darwin relocation diagnostics; risk is accepting invalid expressions or emitting malformed scattered relocations.
