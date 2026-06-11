# Research: sources/llvm-project/llvm/test/MC/X86/signed-coff-pcrel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/signed-coff-pcrel.s`
Purpose: checks signed PC-relative relocation emission in COFF for an instruction referencing `twop32-0b(%eax)`. Important symbols: label `0:`, data symbol `twop32`, and expected `IMAGE_REL_I386_REL32`. Integration role: relocation-kind choice for signed disp32 references on Windows; risk is absolute relocation emission or bad subtraction folding.
