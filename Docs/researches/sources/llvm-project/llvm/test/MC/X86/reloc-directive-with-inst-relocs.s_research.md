# Research: sources/llvm-project/llvm/test/MC/X86/reloc-directive-with-inst-relocs.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-with-inst-relocs.s`
Purpose: verifies `.reloc` entries interleave/group correctly with relocations already implied by instruction/data fixups. Important symbols: `.Lbase`, bytes containing `foo` and `bar`, and `.data` with `.long foo` plus manual `BFD_RELOC_64` relocations. Integration role: relocation ordering stability test; risk is sorting/grouping bugs that reorder manual vs implicit relocations.
