# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_mem_relocs.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_mem_relocs.s`
Purpose: broad Hexagon test for memory, compare, PC-relative add, PC-relative data, and GD_PLT call relocations. Important symbols are `main`, `memb_ext`, `cond_ext`, `pcrel_ext`, `gdplt_call`, `helper`, and `data_val`; integration checks several fixup mask widths. Study note: it is especially useful for understanding how extenders pair with many different instruction classes.
