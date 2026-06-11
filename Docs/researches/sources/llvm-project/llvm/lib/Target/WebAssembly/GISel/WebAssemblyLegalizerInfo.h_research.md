# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyLegalizerInfo.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyLegalizerInfo.h`
- Purpose: declaration of the Wasm `LegalizerInfo` subclass.
- Important symbols: constructor taking `WebAssemblySubtarget`, plus `legalizeCustom`.
- Integration/risk/study notes: simple header; the key study value is that Wasm uses a custom legalization hook, not just declarative tables.
