# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WebAssemblyTypeUtilities.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WebAssemblyTypeUtilities.cpp`
- Purpose: CodeGen-side type conversion helpers between LLVM/SelectionDAG types and Wasm symbol metadata.
- Important logic: `parseMVT`, `toValType`, and `wasmSymbolSetType`, which classifies a symbol as Wasm table or global based on LLVM IR type plus legalized `MVT`s.
- Integration/risk/study notes: depends on generated register info and `MCSymbolWasm`; duplicate `"i64"` case in `parseMVT` is harmless but noisy; aggregate globals are rejected, so global typing support is intentionally narrow.
