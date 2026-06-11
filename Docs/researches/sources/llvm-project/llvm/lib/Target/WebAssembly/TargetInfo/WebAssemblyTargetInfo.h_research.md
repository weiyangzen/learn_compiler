# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/WebAssemblyTargetInfo.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/WebAssemblyTargetInfo.h`
- Purpose: public declarations for Wasm target registration and shared opcode-mapping helpers.
- Important symbols: `getTheWebAssemblyTarget32`, `getTheWebAssemblyTarget64`, `WebAssembly::getStackOpcode`, `getRegisterOpcode`, `getWasm64Opcode`.
- Integration/risk/study notes: this is the cross-subsystem target entry header used by MC, AsmPrinter, and disassembler code.
