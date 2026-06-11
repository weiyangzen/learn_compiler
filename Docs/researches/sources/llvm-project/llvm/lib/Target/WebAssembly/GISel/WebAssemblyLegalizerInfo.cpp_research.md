# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyLegalizerInfo.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyLegalizerInfo.cpp`
- Purpose: GlobalISel legality policy for Wasm scalar integer and floating-point generic ops.
- Important logic: `getActionDefinitionsBuilder` marks integer arithmetic, shifts, population/zero-count ops, extensions/truncations, and float ops as legal/widened/clamped/lowered; `G_SEXT_INREG` is custom if the subtarget has sign-extension instructions.
- Integration/risk/study notes: depends on `WebAssemblySubtarget` and `LegalizerHelper`; `legalizeCustom` only preserves 8/16-bit sign-extend and 32->64 sign-extend as true Wasm legal cases, lowering everything else; visible rules omit vectors/reference types, so those are either unsupported here or handled elsewhere.
