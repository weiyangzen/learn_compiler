# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInfo.h

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInfo.h`
Declares the wasm-specific `TargetInstrInfo` subclass and its override surface. The important symbols are the embedded `WebAssemblyRegisterInfo RI`, the branch-manipulation overrides, `getSerializableTargetIndices`, `getCalleeOperand`, and `isExplicitTargetIndexDef`. Its integration role is mostly as the public interface consumed by backend passes and subtarget setup, with generated opcode/operand enums pulled from `WebAssemblyGenInstrInfo.inc`. Study note: the header is thin, so most behavior lives in the `.cpp`; reading both together is necessary to understand how the TableGen instruction model is exposed to generic LLVM codegen.
