# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/pseudoreloc.i386.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/pseudoreloc.i386.yaml`
Hand-authored 32-bit PE fixture for pseudo-relocation parsing. Important symbols are `___RUNTIME_PSEUDO_RELOC_LIST__`, `___RUNTIME_PSEUDO_RELOC_LIST_END__`, `__pei386_runtime_relocator`, and import/IAT tables plus relocation-like encoded data in `.rdata`/`.data`. It integrates ABI-level readobj tests for MinGW-style runtime pseudo-relocations; risk is high because section bytes, symbol placeholders, and list bounds must remain consistent.
