# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tls64.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tls64.s`
Purpose: wasm64 TLS counterpart of the prior test. Important changes are `__tls_base` as `i64`, `i64.const tls1@TLSREL`, and relocation kind `R_WASM_MEMORY_ADDR_TLS_SLEB64`; otherwise the structure mirrors the wasm32 case. Risk: 64-bit immediate width makes offsets/body bytes more fragile. Study note: compare directly with `tls.s` to see the only widened piece is the address arithmetic, not the stored payload type.
