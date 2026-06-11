# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tls.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tls.s`
Purpose: wasm32 TLS relocation and section-flag test. Important symbols are global `__tls_base`, function `tls_store`, undefined TLS symbol `tls_undefined`, and data `tls1`/`tls2` in `"T"` sections; object checks pin `R_WASM_MEMORY_ADDR_TLS_SLEB`, `R_WASM_GLOBAL_INDEX_LEB`, TLS flags on DATA symbols/segments, and GOT-TLS access via `global.get tls_undefined@GOT@TLS`. Risk: symbol indices and relocation offsets are exact. Study note: TLS is represented through section flags plus symbol flags, not a separate TLS section type in the YAML shown here.
