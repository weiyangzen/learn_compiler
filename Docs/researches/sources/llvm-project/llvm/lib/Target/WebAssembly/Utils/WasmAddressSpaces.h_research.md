# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WasmAddressSpaces.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WasmAddressSpaces.h`
- Purpose: defines Wasm-specific LLVM IR address spaces used by the backend.
- Important symbols: `WASM_ADDRESS_SPACE_DEFAULT`, `WASM_ADDRESS_SPACE_VAR`, `WASM_ADDRESS_SPACE_EXTERNREF`, `WASM_ADDRESS_SPACE_FUNCREF`, plus helpers `isDefaultAddressSpace`, `isWasmVarAddressSpace`, `isValidAddressSpace`.
- Integration/risk/study notes: `isValidAddressSpace` only treats default and var as valid, excluding `externref`/`funcref`; that asymmetry is intentional-looking and worth tracing in callers.
