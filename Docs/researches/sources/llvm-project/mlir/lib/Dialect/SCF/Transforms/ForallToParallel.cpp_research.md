# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ForallToParallel.cpp

## Purpose
This file lowers fully bufferized `scf.forall` operations to `scf.parallel` operations. It is a narrow structural conversion used when `scf.forall` no longer carries tensor outputs and can be represented as a parallel loop with an `scf.reduce` terminator.

## Important APIs/data structures
- `mlir::scf::forallToParallelLoop(RewriterBase &, scf::ForallOp, scf::ParallelOp *)` is the reusable transform API.
- `ForallToParallelLoop` is the pass implementation generated from `SCFForallToParallelLoopBase`.
- `scf::ForallOp` supplies mixed bounds via `getLowerBound`, `getUpperBound`, and `getStep`.
- `scf::ParallelOp` is created with value bounds and takes ownership of the forall region.
- The optional `mapping` attribute is copied to the resulting `scf.parallel`.

## Control Flow
The transform first rejects forall ops with outputs, because only fully bufferized forall loops are supported. It materializes lower bounds, upper bounds, and steps as SSA values, creates an empty `scf.parallel`, erases the initially generated block, and inlines the forall region into the parallel region. The old terminator is replaced with an `scf.reduce`, mapping metadata is propagated, and the forall op is replaced by the new parallel op. The pass walks all forall ops under the operation and signals pass failure if any conversion fails.

## Dependencies
The implementation depends on SCF IR classes, generated pass declarations, SCF transform declarations, and `PatternMatch` rewriting utilities. It does not rely on analysis state or other dialect ops beyond whatever appears inside the inlined forall body.

## Integration Points
The public helper is available to other SCF transforms through `Transforms.h`. The pass factory `mlir::createForallToParallelLoopPass()` exposes the transform to MLIR pass pipelines. The copied `mapping` attribute preserves downstream scheduling or hardware mapping information for users that understand the attribute on `scf.parallel`.

## Risks
The transform is intentionally limited to forall ops with no outputs; applying it before bufferization or destination-style lowering will fail. Replacing the terminator with `scf.reduce` assumes the inlined region has the expected forall terminator shape. The pass currently aborts on the first unsupported forall encountered during the walk, so mixed IR containing both supported and unsupported forall loops can fail the entire pass after earlier rewrites have occurred.

## Test/build signals
Useful test coverage should include successful lowering of a no-output `scf.forall`, rejection of a forall with outputs, preservation of bounds/steps, terminator replacement, and propagation of `mapping`. Build coverage comes from compiling the SCF transforms library and generated pass declarations from `Passes.h.inc`.
