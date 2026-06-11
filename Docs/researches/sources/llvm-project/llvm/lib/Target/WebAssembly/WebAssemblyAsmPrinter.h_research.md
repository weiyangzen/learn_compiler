# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAsmPrinter.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAsmPrinter.h`
- Purpose: declaration of the Wasm `AsmPrinter` subclass and its helper methods/state.
- Important symbols: cached `Subtarget`, `MRI`, `MFI`, `signaturesEmitted`, plus helpers like `getTargetStreamer`, `getMCSymbolForFunction`, `getOrCreateWasmSymbol`, and `emitDecls`.
- Integration/risk/study notes: the implementation relies heavily on persistent per-function/per-module state, so this header marks the key ownership points.
