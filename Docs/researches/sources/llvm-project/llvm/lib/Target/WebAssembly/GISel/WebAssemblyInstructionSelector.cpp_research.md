# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyInstructionSelector.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyInstructionSelector.cpp`
- Purpose: Wasm GlobalISel instruction selector wrapper around TableGen-generated matcher code.
- Important logic: `select` early-outs for already-selected instructions, delegates to `selectImpl` from `WebAssemblyGenGlobalISel.inc`, and manually handles `G_IMPLICIT_DEF` by rewriting it to target `IMPLICIT_DEF` and constraining the destination register class.
- Integration/risk/study notes: depends on `WebAssemblyRegisterBankInfo`, `WebAssemblyInstrInfo`, `WebAssemblyRegisterInfo`, and generated predicate/matcher tables; visible custom fallback is minimal, so unsupported generic opcodes simply fail selection.
