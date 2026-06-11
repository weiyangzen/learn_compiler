# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/data-location.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/data-location.yaml`
Purpose: ELF+DWARF YAML fixture testing `DATA` symbolization with source locations, including offset/addend-based locations.

Important symbols/configuration: Defines AArch64 shared object with globals `bss_global`, `data_global`, `str`, local statics `alpha`, `beta`, and `_ZZ1fvE15function_global`; DWARF includes `debug_addr`, location expressions, and explicit note about `DW_OP_addrx ... DW_OP_plus_uconst 0x4`.

Dependencies: `yaml2obj`, `llvm-symbolizer`, `llvm-dwarfdump`; ELF, DWARF5, AArch64 relocation semantics.

Integration role: High-value fixture for data-symbol lookup, source mapping, and DWARF location-expression interpretation, not just symbol-table lookup.

Risks: Very hand-crafted; section addresses, relocations, dynamic symbols, and DWARF tables must stay internally consistent. Comment explains why this is a YAML blob rather than a compiled test.

Study notes: Focus on `.rela.dyn`, symbol table object sizes/addresses, and DWARF `debug_addr`/location encodings.
