# Research: sources/llvm-project/polly/include/polly/Support/ScopHelper.h

## Purpose

`ScopHelper.h` declares common Polly helper types and LLVM-IR utilities used around SCoP construction, analysis, and code generation. It includes assumption recording, memory-access instruction abstraction, region simplification hooks, SCEV expansion support, loop metadata helpers, and utilities for debug calls and loop attributes.

## Important APIs/Data Structures

- `AssumptionKind`: categorizes assumptions such as aliasing, inbounds, wrapping, profitability, error blocks, invariant loads, and delinearization.
- `AssumptionSign`: distinguishes assumptions from restrictions.
- `Assumption`: stores kind, sign, ISL set, debug location, optional block, and runtime-check requirement.
- `RecordedAssumptionsTy`: vector of recorded assumptions.
- `recordAssumption`: appends assumptions for later integration into SCoP context.
- `ValueMapT`, `InvariantLoadsSetTy`, `ParameterSetTy`, `BoxedLoopsSetTy`.
- `MemAccInst`: proxy over load, store, memory intrinsic, and call instructions.
- `simplifyRegion`, `splitEntryBlockForAlloca`, `expandCodeFor`.
- Loop/region helpers: `getLoopSurroundingScop`, `getNumBlocksInLoop`, `getNumBlocksInRegionNode`, `getRegionNodeLoop`.
- Analysis helpers: `isHoistableLoad`, `isIgnoredIntrinsic`, `canSynthesize`, `getUseBlock`, `getFirstNonBoxedLoopFor`.
- Debug-call helpers: `isDebugCall`, `hasDebugCall`.
- Loop metadata helpers: `findMetadataOperand`, `getBooleanLoopAttribute`, `getOptionalIntLoopAttribute`, `hasDisableAllTransformsHint`.
- `BandAttr` and ISL loop-attribute helpers: `getIslLoopAttr`, `createIslLoopAttr`, `isLoopAttr`, `getLoopAttr`.

## Control Flow

`MemAccInst` is the only substantial inline implementation. It stores a single `llvm::Instruction *` and dispatches each query based on the concrete instruction kind. Load/store methods forward to LLVM instruction APIs; memory intrinsics use destination and volatility APIs; calls are treated as simple, unordered, non-atomic accesses with no pointer/value operand in this proxy.

The rest of the file declares helper routines. Their documented flow covers recording assumptions first and adding them once parameter context is complete, simplifying regions while updating analyses, expanding SCEVs with Polly-specific constructs, and retrieving loop metadata as typed values.

## Dependencies

The file includes LLVM ADT, ScalarEvolution, instruction, intrinsic, value-handle headers, and `isl/isl-noexceptions.h`. It forward-declares several LLVM analysis classes and Polly `Scop`/`ScopStmt`.

It also specializes `llvm::simplify_type<polly::MemAccInst>` so LLVM casting utilities can treat `MemAccInst` as an `Instruction *`.

## Integration Points

This header sits at a central boundary between LLVM IR and Polly modeling. SCoP detection records assumptions through it; access modeling uses `MemAccInst`; code generation uses `expandCodeFor`; analyses use the loop, region, synthesis, and hoistability helpers; schedule metadata uses `BandAttr` stored in `isl::id` user pointers.

## Risks

- `MemAccInst::isa(const llvm::Value *V)` calls LLVM `isa` directly on the pointer; callers must avoid null except where a `cast_or_null` path exists.
- `get()` and operation-specific accessors assert or reach `llvm_unreachable` for null or unsupported operation kinds.
- Calls are admitted into `MemAccInst` but many memory-specific queries return conservative placeholder behavior; users must understand that not all proxies expose pointer/value operands.
- `BandAttr` ownership is transferred into an `isl::id`; duplicate creation for the same loop is explicitly forbidden by the comments.
- Region simplification allows null analysis pointers, but comments warn regions work properly only if DominatorTree and RegionInfo are kept updated.

## Test/Build Signals

The header guard is `POLLY_SUPPORT_IRHELPER_H`. Inline `MemAccInst` behavior is guarded by assertions and `llvm_unreachable` paths. Build coverage depends on LLVM casting specialization and on signatures staying compatible with LLVM IR classes and ScalarEvolution APIs.
