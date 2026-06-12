# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ParallelForToNestedFors.cpp

## Purpose
This file converts an `scf.parallel` operation into a nest of `scf.for` loops. It linearizes the parallel dimensions into sequential nested loops while preserving the original loop body.

## Important APIs/data structures
- `mlir::scf::parallelForToNestedFors(RewriterBase &, scf::ParallelOp)` is the reusable conversion API.
- `scf::LoopNest` carries the generated nested `scf.for` operations.
- `scf::buildLoopNest` creates the loop nest from lower bounds, upper bounds, and steps.
- `ParallelForToNestedFors` is the pass wrapper.

## Control Flow
The conversion rejects `scf.parallel` operations with results, because reductions are not supported. It captures the parallel bounds and steps, builds an equivalent nest of `scf.for` operations, maps the generated induction variables to the original parallel body arguments, erases the parallel terminator, inlines the original body before the innermost `scf.for` terminator, and erases the original parallel op. The pass walks all parallel loops and attempts the conversion; failures are debug-logged but do not abort the whole pass.

## Dependencies
The file depends on SCF IR, generated pass declarations, SCF transform declarations, pattern rewriting, and LLVM debug support.

## Integration Points
The public helper can be used directly by lowering pipelines that need sequential loops. The pass factory `createParallelForToNestedForsPass()` exposes the conversion to pass pipelines. The output is standard `scf.for` IR that can be consumed by canonicalization, loop transforms, and lowerings that do not support `scf.parallel`.

## Risks
Parallel loops with reductions/results are skipped. Semantically, converting parallel execution to sequential loops is valid only when downstream consumers accept loss of parallel structure. The pass continues after failed conversions, so pipelines must inspect IR if they require all parallel loops to be lowered.

## Test/build signals
Tests should cover multi-dimensional conversion, induction variable remapping, body inlining, terminator handling, rejection of parallel results, and mixed modules where unsupported loops remain. Build signals are SCF transforms and generated pass definitions.
