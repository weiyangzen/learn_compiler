# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsFastISel.cpp

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsFastISel.cpp`
- Purpose: implements a limited MIPS `FastISel` path for simple O32-style codegen, covering common integer ops, simple FP conversions, loads/stores, branches, calls, returns, and a few intrinsics without going through full SelectionDAG.
- Important symbols/config: nested `Address` tracks reg/frame-index bases plus offset and optional `GlobalValue`; `UnsupportedFPMode` disables most FP fast paths when FP64 or soft-float is in use; helpers like `computeAddress`, `materialize*`, `emitLoad/Store`, `emitCmp`, `emitIntExt`, and `fastLowerArguments/Call` encode the supported subset. There is a special `fastEmitInst_rr` fixup for `MUL` to dead-define `HI0/LO0`.
- Dependencies/integration/risks: depends on `MipsFunctionInfo` for GOT base materialization and on calling-convention helpers from generated `MipsGenCallingConv.inc`. The supported surface is intentionally narrow: mostly 32-bit/simple scalar types, no vectors, no TLS materialization, no varargs/tail calls/FastCC, no stack-passed call args, no unsigned FP-to-int, and many cases fall back. Study note: calls only proceed when the callee resolves to a `GlobalValue`/symbol and argument lowering stays register-only.
