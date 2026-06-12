# Research: sources/llvm-project/mlir/lib/Transforms/RemoveDeadValues.cpp

## Purpose

`RemoveDeadValues.cpp` implements a liveness-driven optimization pass that removes unused SSA values and associated structural operands/results across functions, branches, region-branch operations, and simple side-effect-free operations. Its stated optimizations include removing dead function arguments, dead function returns across all callers, dead region-branch operands/results/arguments, and dead memory-effect-free operations.

## Important APIs/Data Structures

- `RunLivenessAnalysis`, `Liveness`, and `DeadCodeAnalysis` provide the dataflow signal used to decide whether values are live.
- `RDVFinalCleanupList` batches pending modifications so analysis is collected before IR mutation.
- `FunctionToCleanUp`, `ResultsToCleanup`, `OperandsToCleanup`, `BlockArgsToCleanup`, and `SuccessorOperandsToCleanup` describe deferred edits.
- `DenseSet<Value> nonLiveSet` tracks values already scheduled as dead, complementing the analysis state.
- `FunctionOpInterface`, `CallOpInterface`, `RegionBranchOpInterface`, and `BranchOpInterface` drive specialized cleanup paths.
- `ub::PoisonOp` and `ub::UnreachableOp` are used to preserve IR validity when dead values or terminators must be replaced before cleanup.
- `TrackingListener` records newly inserted poison ops so unused poison can be erased after rewrites.

## Control Flow

The pass walks the operation tree once. Function-like ops are skipped when public/external or referenced by non-call users; otherwise it identifies dead arguments, dead call-site operands, and return positions unused by all callers. Region-branch ops are either removed entirely when memory-effect-free and result-dead, or have forwarded dead operands replaced with poison. Branch ops remove dead successor operands and block arguments, unless a dead non-forwarded operand makes the whole branch dead. Other non-call, non-terminator operations are treated as simple ops and erased if dead operands prove them dead or if all results are dead and the op is memory-effect-free.

After collection, `cleanUpDeadVals()` applies edits in a deliberate order: block arguments, successor operands, functions, operands, results, operations, then dead poison ops. This order avoids deleting owners before nested block and operand lists are repaired. If the `canonicalize` option is enabled, the pass collects region-branch canonicalization patterns and applies them greedily.

## Dependencies

The file depends on MLIR dataflow analyses, UB dialect operations, symbol tables, function/call/control-flow interfaces, side-effect interfaces, fold utilities, rewrite infrastructure, and generated transform pass declarations. LLVM containers and debug logging support collection, bit-vector bookkeeping, and diagnostics.

## Integration Points

The pass integrates with MLIR's generated `RemoveDeadValuesPassBase` and requests `RunLivenessAnalysis` through pass analysis management. It relies on interface contracts for eraseable function arguments/results, call argument ranges, branch successor operand mutation, region-branch successor-input mapping, and operation canonicalization pattern registration. UB dialect operations are an explicit integration point for maintaining valid SSA after destructive rewrites.

## Risks

The pass is intentionally global within the current operation, so incorrect liveness or unknown liveness must be handled conservatively; the code treats missing liveness as live. Function cleanup is limited to call-only symbol uses to avoid breaking non-call symbol users. Call-site cleanup has segment-aware handling because generic operand erasure can corrupt operations with operand segment attributes. Poison insertion keeps IR valid but can leave simplification opportunities to later canonicalization. Erasing branch operands and block arguments requires matching bit-vector sizes; repeated access paths are guarded by size checks.

## Test/Build Signals

Tests should cover dead function arguments, dead returns across multiple callers, public/external functions remaining unchanged, non-call symbol references blocking function cleanup, branch successor operand erasure, dead non-forwarded branch operands, region-branch poison replacement, terminator replacement with `ub.unreachable`, and canonicalization failure signaling. Build signals include availability of the liveness analysis, UB dialect ops, and all referenced interfaces.
