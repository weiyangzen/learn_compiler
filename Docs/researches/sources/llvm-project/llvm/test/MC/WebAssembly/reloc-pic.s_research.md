# Research: sources/llvm-project/llvm/test/MC/WebAssembly/reloc-pic.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-pic.s`
Purpose: PIC/GOT relocation test on `wasm32`, including `@GOT`, `@MBREL`, and `@TBREL`. Important symbols are imported `default_func`, undefined data `default_data`, globals `__memory_base`/`__table_base`, local `hidden_func`, local data `.L.hidden_data`, and under `REF-` an extra local table `mytable`; YAML checks imported GOT globals, code relocations `R_WASM_GLOBAL_INDEX_LEB`, `R_WASM_MEMORY_ADDR_REL_SLEB`, `R_WASM_TABLE_INDEX_REL_SLEB`, element/data segments, and linking symbols. Risk: very sensitive to symbol/section numbering and raw function bodies. Study note: this is the main object-level reference for how LLVM models Wasm PIC through imported globals rather than ELF-style GOT sections.
