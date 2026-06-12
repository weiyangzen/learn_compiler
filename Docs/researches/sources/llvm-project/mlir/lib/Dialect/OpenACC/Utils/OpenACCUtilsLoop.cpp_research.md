# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Utils/OpenACCUtilsLoop.cpp

## Purpose
Provides utility functions for cloning OpenACC regions and converting OpenACC loops to SCF constructs.

## Important APIs/data structures
Public helpers include `cloneACCRegionInto`, `wrapMultiBlockRegionWithSCFExecuteRegion`, `convertACCLoopToSCFFor`, `convertACCLoopToSCFParallel`, and `convertUnstructuredACCLoopToSCFExecuteRegion`. Internal helpers calculate trip counts, map ACC IVs to SCF IVs with casts, normalize IV uses, and clone regions into loop bodies.

## Control Flow
Loop conversion normalizes ACC loop bounds to `lb=0`, `step=1`, and `ub=tripCount`, creates nested `scf.for` or multidimensional `scf.parallel`, casts normalized IVs back to original types, clones or wraps the ACC body, denormalizes IV uses via `iv * original_step + original_lb`, and optionally coalesces nested `scf.for` loops. Region cloning handles `acc.yield`/`acc.terminator` replacement and block splicing.

## Dependencies
Depends on Arith dialect and utilities, OpenACC dialect, SCF dialect and utilities, IR mapping, region utilities, and LLVM error handling.

## Integration Points
Used by host specialization, if-clause host fallback, recipe materialization, and other passes needing SCF-compatible loop forms or region cloning.

## Risks
`cloneACCRegionInto` supports only single-block source regions and calls `llvm_unreachable` otherwise. Trip count calculation assumes signed integer division and normalized positive SCF steps. Inclusive upper-bound handling must match frontend conventions. Denormalization rewrites IV uses except its own arithmetic ops.

## Test/build signals
Tests should cover positive and negative original steps, inclusive/exclusive bounds, IV type casts, nested loops, collapse coalescing, multi-block execute-region wrapping, unstructured loops, and yield/result replacement.
