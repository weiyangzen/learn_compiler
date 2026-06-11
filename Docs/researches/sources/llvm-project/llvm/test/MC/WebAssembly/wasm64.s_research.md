# Research: sources/llvm-project/llvm/test/MC/WebAssembly/wasm64.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/wasm64.s`
Purpose: wasm64-specific smoke/object test for 64-bit memories, globals, tables, relocations, and addressing. Important symbols are globals `myglob64`/`__stack_pointer`, table `externref_table`, function `test`, and data `.L.str`; coverage includes 64-bit base addresses for loads/stores, relocatable offsets in code and data, imported 64-bit globals, 64-bit table limits, and 64-bit relocation kinds in CODE/DATA. Risk: raw body bytes and relocation offsets are tightly pinned. Study note: this is the main reference for what actually changes in MC output when moving from `wasm32` to `wasm64`.
