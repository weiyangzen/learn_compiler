# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInfo.cpp

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInfo.cpp`
Implements `TargetInstrInfo` behavior specific to wasm machine instructions. Key methods are the constructor wiring in `ADJCALLSTACKDOWN`, `ADJCALLSTACKUP`, and `CATCHRET`; `isReMaterializableImpl` overriding constant instructions; `copyPhysReg` selecting a wasm copy opcode by register class; `commuteInstructionImpl` refusing to reorder stackified operands; and branch analysis/insertion/removal around `BR_IF`, `BR_UNLESS`, and `BR`. It depends on generated `WebAssemblyGenInstrInfo.inc`, `WebAssemblyFunctionInfo`, register info, and helper utilities like `WebAssembly::getCalleeOp`/`isLocalSet`/`isLocalTee`. Risks/study notes: `analyzeBranch` intentionally gives up once CFG has been stackified, branch conditions are encoded as a boolean immediate plus a condition operand, and only `local.set`/`local.tee` are exposed as explicit target-index defs for debug tracking.
