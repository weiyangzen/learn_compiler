# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTypeUtilities.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTypeUtilities.cpp`
- Purpose: MC-side string/type/signature utilities for Wasm value types.
- Important logic: `parseType`, `parseBlockType`, `anyTypeToString`, `typeListToString`, `signatureToString`, and `regClassToValType`.
- Integration/risk/study notes: depends on `BinaryFormat/Wasm` and generated register-class IDs; coverage is explicit to visible scalar/ref/v128 types, and unknown inputs collapse to `Invalid`/`"invalid_type"`.
