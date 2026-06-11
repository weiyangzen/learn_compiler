# Research: sources/llvm-project/llvm/test/MC/X86/reloc-directive-elf-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-elf-64.s`
Purpose: ELF64 `.reloc` coverage, including explicit addends in `Rela`, GOTPCRELX variants, and BFD relocation aliases. Important symbols: `foo`, `.data+2`, `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`. Integration role: validates 64-bit relocation emission and addend retention; risk is kind-mapping or addend-placement bugs.
