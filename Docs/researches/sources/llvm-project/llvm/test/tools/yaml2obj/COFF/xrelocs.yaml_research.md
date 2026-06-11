# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/xrelocs.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/xrelocs.yaml`
Purpose: verifies COFF extended relocation-table handling with `IMAGE_SCN_LNK_NRELOC_OVFL`. Important config: section has two actual relocations but encoded relocation count `65535`, requiring overflow semantics; alignment `16` is also checked. Integration role: ABI-sensitive coverage for large-relocation-count section headers. Study note: the test keeps the relocation list tiny while forcing the overflow flag, which isolates header logic from scale.
