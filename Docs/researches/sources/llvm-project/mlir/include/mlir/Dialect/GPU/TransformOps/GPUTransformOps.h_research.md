# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/TransformOps/GPUTransformOps.h

## Purpose
Declares generated GPU transform ops and implementation helper entry points for mapping `scf.forall` operations to GPU blocks and threads.

## Important APIs/data structures
Includes generated `GPUTransformOps.h.inc`. Public helper APIs include `mapForallToBlocksImpl`, `mapOneForallToThreadsImpl`, `mapNestedForallToThreadsImpl`, and `registerTransformDialectExtension`. `GpuIdBuilder` is forward declared for mapping strategy injection.

## Control flow
Transform ops call these helpers with a `RewriterBase`, transform operation context, target `scf::ForallOp` or operation, static grid/block dimensions, warp size, and synchronization policy. The helpers rewrite induction variables to GPU ids and may alter launch dimensions.

## Dependencies
Includes SCF IR, Transform dialect interfaces, and pattern matching. It forward declares `gpu::GpuOp` and uses `DiagnosedSilenceableFailure` for transform-dialect error reporting.

## Integration points
Definitions are driven by `GPUTransformOps.td`; utility builders come from `TransformOps/Utils.h`. The extension registration makes GPU transform ops available to the transform dialect registry.

## Risks
The helper comments state dynamic trip counts and dynamic grid/block dimensions are unsupported. Callers must pass correctly sized dimension arrays and ensure insertion points dominate rewritten uses.

## Test/build signals
Build should confirm generated op declarations are available. Transform tests should cover successful forall-to-block/thread mapping, ignored targets, silenceable failures, and dynamic-dimension rejection.
