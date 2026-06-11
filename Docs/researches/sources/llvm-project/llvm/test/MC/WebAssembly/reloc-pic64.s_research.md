# Research: sources/llvm-project/llvm/test/MC/WebAssembly/reloc-pic64.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-pic64.s`
Purpose: wasm64 counterpart of the PIC/GOT test. Important configuration changes are 64-bit memory/table/global types (`__memory_base`, `__table_base`) and 64-bit relocations `R_WASM_MEMORY_ADDR_REL_SLEB64` / `R_WASM_TABLE_INDEX_REL_SLEB64`; the rest of the structure mirrors the 32-bit case. Risk: body bytes and relocation offsets are specific to 64-bit immediates. Study note: compare this directly with `reloc-pic.s` to see which pieces widen and which remain 32-bit imported GOT globals.
