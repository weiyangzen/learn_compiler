# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyRegisterBankInfo.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyRegisterBankInfo.cpp`
- Purpose: register-bank mapping policy for Wasm GlobalISel.
- Important logic: uses generated mapping when available for non-generic/non-copy instructions, otherwise infers operand bank from `LLT` kind+bitwidth and maps only to four partial mappings: `I32`, `I64`, `F32`, `F64`; no partial mappings are attempted.
- Integration/risk/study notes: depends on `MachineRegisterInfo`, `TargetRegisterInfo`, and `WebAssemblyGenRegisterBank.inc`; unsupported or untyped operands return invalid mappings, and visible code does not cover vector or reference-type banks, which is a key limitation to verify against the rest of the backend.
