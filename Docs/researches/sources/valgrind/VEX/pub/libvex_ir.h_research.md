# Research: sources/valgrind/VEX/pub/libvex_ir.h

## Purpose

`libvex_ir.h` is the public contract for VEX's architecture-neutral IR. It documents the IR model, defines the tagged structures for types, constants, expressions, statements, dirty helper effects, atomic operations, guarded memory operations, type environments, and superblocks, and declares constructors, printers, copiers, type queries, and sanity checks used by VEX front ends, optimizers, back ends, and instrumentation tools.

## Important APIs and Data Structures

- `IRType`, `IREndness`, `IRConstTag`, `IRConst`, `IRTemp`, and `IRRegArray` describe typed scalar/vector values, memory byte order, constants, SSA temporaries, and circular guest-state register arrays.
- `IROp` is the large primitive-operation enum covering integer arithmetic, comparisons, conversions, IEEE floating point, decimal floating point, SIMD, crypto/hash, saturation, permutation, and architecture-specific operations. `typeOfPrimop()` and `primopMightTrap()` are the key semantic queries.
- `IRExpr` is a tagged expression union: `Get`, `GetI`, `RdTmp`, `Qop`, `Triop`, `Binop`, `Unop`, `Load`, `Const`, `CCall`, `ITE`, plus helper-only `VECRET` and `GSPTR`.
- `IRStmt` is a tagged statement union: metadata (`IMark`, `AbiHint`), guest state writes (`Put`, `PutI`), SSA writes (`WrTmp`), memory (`Store`, `LoadG`, `StoreG`), atomics (`CAS`, `LLSC`), dirty helper calls, memory bus events, and conditional side exits.
- `IRDirty`, `IRCallee`, `IREffect`, `IRCAS`, `IRPutI`, `IRStoreG`, `IRLoadG`, `IRMBusEvent`, `IRJumpKind`, `IRTypeEnv`, and `IRSB` are the supporting records for helper calls, guest/memory effects, atomics, guarded operations, fences, dispatcher exits, temporary typing, and superblocks.
- Public helpers include `IRConst_*`, `IRExpr_*`, `IRStmt_*`, `mkIRExprVec_*`, `mkIRExprCCall()`, `emptyIRSB()`, `addStmtToIRSB()`, `newIRTemp()`, `typeOfIRExpr()`, `sanityCheckIRSB()`, `isFlatIRSB()`, and `vex_inject_ir()`.

## Control Flow

Front ends translate guest instructions into `IRSB` superblocks. A block owns a type environment, an ordered statement array, a final `next` expression, a final `jumpkind`, and the guest IP offset that must be updated at exits. `IMark` statements partition generated IR by source instruction; `Exit` statements provide early exits and final `next` handles fallthrough or terminal transfer.

Expressions model side-effect-free values and statements model side effects. Temporaries are SSA: `newIRTemp()` records each temp type and `WrTmp` assigns it once. Instrumentation normally sees flattened IR, where expression arguments are atoms (`RdTmp` or `Const`), which simplifies insertion and analysis.

Guest state flows through explicit `Get`/`Put` offsets or indexed `GetI`/`PutI` register arrays. Guest memory flows through loads/stores and guarded variants. Unusual helper behavior is represented through `IRDirty`, where declared effects tell tools and optimizers what guest state or memory may be read or written.

## Dependencies

The header includes `libvex_basictypes.h` for fixed-width VEX types and uses `HChar`, `Bool`, `Int`, `UInt`, `ULong`, `Addr`, `HWord`, and floating-point typedefs from that base. Its comments reference guest-state layout headers such as `libvex_guest_<arch>.h`, dispatcher conventions in `libvex.h`, and emulation-note values. Implementations of the declared constructors and type checkers live outside this header.

## Integration Points

This is the shared ABI between VEX lifters, optimizers, register allocators, code generators, and Valgrind tools. Tools rely on `IMark`, `AbiHint`, explicit memory operations, dirty-call effect declarations, and jump kinds for instrumentation correctness. Front ends rely on exact enum ordering for selected operation families; back ends rely on `IROp` typing, helper-call ABI fields, rounding-mode encodings, and atomic/LLSC alignment rules.

## Risks

Many enum numeric values and selected ordering relationships are part of internal contracts; changing them can break front-end generation, back-end selection, or dispatcher return mapping. Incorrect `IRRegArray` descriptors or dirty-helper effect declarations can create optimizer aliasing bugs and unsound instrumentation. `CCall` helpers must remain pure; stateful helpers belong in `IRDirty`. Guarded loads/stores and `ITE` are strict, so assuming short-circuit behavior is incorrect. The IR must remain typed, SSA, and optionally flat when requested by consumers.

## Test and Build Signals

Good signals include successful VEX and Valgrind builds across supported targets, `sanityCheckIRSB()` acceptance for generated blocks, no SSA/type errors during translation and optimization, stable pretty-printer output, correct tool instrumentation around memory/register effects, and target tests covering dirty helpers, atomics, guarded memory, SIMD/FP primops, and dispatcher jump kinds.
