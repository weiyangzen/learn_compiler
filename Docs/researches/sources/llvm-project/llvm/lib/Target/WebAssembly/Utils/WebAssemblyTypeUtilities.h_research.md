# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WebAssemblyTypeUtilities.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WebAssemblyTypeUtilities.h`
- Purpose: declares LLVM IR type predicates and CodeGen-side Wasm type utilities.
- Important symbols: `isWebAssemblyExternrefType`, `isWebAssemblyFuncrefType`, `isWebAssemblyReferenceType`, `isWebAssemblyTableType`, `parseMVT`, `toValType`, `wasmSymbolSetType`.
- Integration/risk/study notes: this header is the bridge from IR-level pointer/array encodings to MC symbol typing.
