# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/pseudoreloc.x86_64.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/pseudoreloc.x86_64.yaml`
64-bit counterpart to the previous pseudo-reloc fixture. It keeps the same logical structure but uses AMD64 headers, 64-bit addresses, and symbol names without leading underscores. Study note: together these files validate architecture-specific decoding of the same runtime relocation concept.
