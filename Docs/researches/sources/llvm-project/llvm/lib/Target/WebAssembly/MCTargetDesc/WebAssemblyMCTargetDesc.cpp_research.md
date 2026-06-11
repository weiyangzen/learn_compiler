# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTargetDesc.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTargetDesc.cpp`
- Purpose: central MC-layer registration for Wasm targets.
- Important logic: builds/registers `MCAsmInfo`, `MCInstrInfo`, `MCRegisterInfo`, `MCInstPrinter`, `MCCodeEmitter`, `MCAsmBackend`, `MCSubtargetInfo`, and object/asm/null target streamers for both wasm32 and wasm64; defaults empty CPU to `"generic"`.
- Integration/risk/study notes: this is the static-init entrypoint `LLVMInitializeWebAssemblyTargetMC`; syntax variant is fixed to `0`.
