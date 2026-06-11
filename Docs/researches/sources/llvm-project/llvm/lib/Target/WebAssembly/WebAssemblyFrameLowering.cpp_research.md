# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFrameLowering.cpp

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFrameLowering.cpp`
- Purpose: implements WebAssembly frame/prologue/epilogue lowering, including stack-pointer globalization via `__stack_pointer`, frame/base pointer policy, red-zone use, EH-related SP preservation, and promotion of some allocas into wasm locals.
- Important symbols:
  - `getLocalForStackObject` lazily converts eligible frame objects in wasm var address spaces into `TargetStackID::WasmLocal`, recording local index in object offset and local count in object size.
  - `hasBP`, `hasFPImpl`, `hasReservedCallFrame`, `needsSPForLocalFrame`, `needsPrologForEH`, `needsSP`, `needsSPWriteback` define frame strategy from `MachineFrameInfo`, explicit SP uses, EH mode, red-zone eligibility, and alignment requirements.
  - `emitPrologue` loads `__stack_pointer`, optionally materializes base/frame pointers, subtracts stack size, aligns SP, and conditionally writes SP back to the global.
  - `emitEpilogue` reconstructs final SP from BP/FP/SP plus stack size and writes it back when required.
  - `writeSPToGlobal` centralizes emission of `GLOBAL_SET_{I32,I64} __stack_pointer`.
- Dependencies/integration:
  - Interacts with `WebAssemblyFunctionInfo` for params/locals/base-pointer vreg tracking, `WebAssemblySubtarget` for 32/64-bit opcode selection, and `MachineFrameInfo`/`MachineRegisterInfo`.
  - Uses external symbol `__stack_pointer` as the user stack abstraction instead of a hardware SP.
- Risks:
  - Frame-object metadata is overloaded: stack object offset/size store wasm-local bookkeeping, so any consumer assuming normal meanings must respect `WasmLocal` stack IDs.
  - EH/SP writeback logic is policy-heavy and easy to regress when changing red-zone or frame-address behavior.
  - Comments note missing CFI emission and wasm64 TODOs.
- Study notes:
  - WebAssembly has no callee-saved-register save/restore here.
  - FP points to bottom of fixed-size locals, not a saved prior FP, enabling positive offsets.
