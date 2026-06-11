# Research: sources/llvm-project/llvm/test/MC/X86/macho-reloc-errors-x86_64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/macho-reloc-errors-x86_64.s`
Purpose: negative Mach-O relocation coverage for 64-bit Darwin, checking unsupported absolute addressing, bad GOT/PLT/TLVP usage, identical-base subtraction, and unsupported PC-relative differences. Important symbols are `thing`, `thing2`, and modifiers `@GOT/@PLT/@TLVP`. Integration role: exercises relocation-expression validation before emission; risk is relaxed checking that would misencode Mach-O relocations.
