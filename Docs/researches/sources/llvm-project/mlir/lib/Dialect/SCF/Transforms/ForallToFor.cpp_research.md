# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ForallToFor.cpp

## Purpose

`ForallToFor.cpp` implements conversion from `scf.forall` to nested sequential `scf.for` loops. It provides both the reusable `scf::forallToForLoop()` helper and the `scf-forall-to-for` pass.

## Important APIs/data structures

- `mlir::scf::forallToForLoop(RewriterBase &, scf::ForallOp, SmallVectorImpl<Operation *> *)` performs the rewrite and optionally returns the generated loop operations.
- `ForallToForLoop` is the generated pass wrapper based on `SCFForallToForLoopBase`.
- `createForallToForLoopPass()` returns the pass instance.
- The implementation uses `scf::LoopNest` from `scf::buildLoopNest()` to create the replacement nested loops.

## Control Flow

The helper sets the insertion point at the `scf.forall`. It first checks whether the forall has outputs. Shared outputs are currently unsupported, so it emits a warning and returns success without rewriting that op.

For output-free forall loops, the helper materializes lower bounds, upper bounds, and steps as values, then calls `scf::buildLoopNest()` to create a perfectly nested sequence of `scf.for` loops. It collects the induction variables of the generated loops in loop order.

The original forall terminator is erased. The forall body block is inlined into the innermost generated for body immediately before that body's terminator, with the collected for induction variables replacing the original forall thread-index block arguments. The original forall op is erased. If the caller passed a results vector, the generated loops are moved into that vector for transform-handle reporting.

The pass walks every `scf.forall` under the current operation, invokes the helper, and signals pass failure if any conversion returns failure.

## Dependencies

- `mlir/Dialect/SCF/Transforms/Passes.h` and generated pass declarations.
- SCF IR for `ForallOp`, `ForOp`, and loop nest utilities.
- SCF transform declarations for the helper signature.
- Pattern rewriting infrastructure for region inlining and erasure.

## Integration Points

- `SCFTransformOps.cpp` calls `forallToForLoop()` from the `ForallToForOp` transform op and uses the optional result vector to map generated loops back to transform results.
- `buildLoopNest()` is implemented in `SCF.cpp`; this conversion depends on its nested-loop construction and default terminators.
- The pass provides a pipeline-level lowering path from parallel forall semantics to sequential loops for targets or analyses that do not support `scf.forall`.

## Risks

- Shared outputs are skipped with a warning rather than transformed. Pipelines must bufferize or otherwise remove outputs before expecting complete conversion.
- The rewrite assumes the forall rank is nonzero because it uses `loopNest.loops.back()`. A rank-zero forall would need separate handling.
- Erasing the forall terminator before inlining is valid for output-free forall but would lose combining semantics for output-carrying forall loops, which is why those are rejected.
- The sequential lowering removes parallel execution semantics; it is appropriate for lowering but not for transformations that need to preserve parallel scheduling intent.

## Test/build signals

- Build depends on generated `GEN_PASS_DEF_SCFFORALLTOFORLOOP` declarations and the SCF transforms library.
- Pass tests should verify N-dimensional forall conversion into N nested `scf.for` loops with correct lower/upper/step values and induction-variable replacement.
- Tests should cover the warning/skip behavior for forall ops with shared outputs.
- Transform dialect tests should verify that `ForallToForOp` receives one result handle per generated loop.
