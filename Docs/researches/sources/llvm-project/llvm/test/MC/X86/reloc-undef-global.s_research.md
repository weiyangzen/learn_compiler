# Research: sources/llvm-project/llvm/test/MC/X86/reloc-undef-global.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/reloc-undef-global.s`
Purpose: tests how a global alias `bar = foo + 4` is represented when `foo` is undefined, comparing ELF and Mach-O relocation behavior. Important symbols: global `bar`, emitted `.long bar`. Integration role: symbol alias plus relocation semantics across formats; risk is losing the addend on ELF or resolving to the wrong symbol name on Mach-O.
