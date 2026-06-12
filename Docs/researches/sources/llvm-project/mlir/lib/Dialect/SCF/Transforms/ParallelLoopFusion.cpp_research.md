# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ParallelLoopFusion.cpp

## Purpose
This file implements conservative fusion of adjacent top-level `scf.parallel` loops. It fuses loops with equal iteration spaces when no incompatible memory dependencies exist, including selected memref and vector access patterns.

## Important APIs/data structures
- `mlir::scf::naivelyFuseParallelOps(Region &, function_ref<bool(Value, Value)>)` is the reusable fusion driver.
- `ParallelLoopFusion` is the pass wrapper and uses `AliasAnalysis`.
- `equalIterationSpaces`, `hasNestedParallelOp`, and `isFusionLegal` gate legality.
- Memory matching helpers cover `memref.load/store`, `vector.transfer_read/write`, and `vector.load/store`.
- `IRMapping` maps induction variables between candidate loops.
- `fuseIfLegal` builds a new fused `scf.parallel`, merges init values/reductions, inlines both bodies, and replaces old results.

## Control Flow
The region driver scans each block for chains of adjacent top-level `scf.parallel` ops separated only by memory-effect-free, regionless operations. For each adjacent pair, it checks for nested parallel loops, equal bounds and steps, and bidirectional absence of incompatible read/write dependencies. The dependency logic records stores/writes in one loop, resolves base memrefs through trivial aliases and subviews, uses alias analysis for uncertain bases, and allows reads only when they refer to the exact same written location or supported vector lane range. If direct legality fails for a two-dimensional symmetric second loop, the code may interchange the second loop and retry. Legal loops are fused by creating a new parallel op with concatenated init values and reductions, inlining both bodies, and erasing the originals.

## Dependencies
The implementation depends on alias analysis, affine ops, index ops, memref IR and utilities, SCF IR/transforms/utils, vector ops, builders, operation equivalence, pattern matching, side-effect interfaces, dominance, and several LLVM ADTs.

## Integration Points
The pass factory `createParallelLoopFusionPass()` exposes the transform. The reusable `naivelyFuseParallelOps` can be used by custom passes with a caller-provided alias predicate. The transform relies on `MemoryEffectOpInterface` where available and on memref/vector-specific access recognition for practical fusion cases.

## Risks
Legality is conservative but complex. Unsupported memory-writing ops interrupt fusion, while many ops without memory-effect interfaces are skipped for now. Equality of iteration spaces is operand identity based and does not prove equivalent constants or aliases. Vector write to scalar load matching has many shape, permutation, subview, and constant-bound assumptions. Fusion can change code size and reduction ordering structure, so result replacement and reduction-region inlining must be tested carefully.

## Test/build signals
Tests should cover simple fusion, refusal with side effects between loops, nested parallel rejection, unequal bounds rejection, reductions/results merging, alias-dependent rejection, same-index memref load/store acceptance, vector transfer/write lane acceptance, rank-reducing subview cases, and two-loop interchange retry. Build signals include alias analysis, memref/vector dialect support, and side-effect interface linkage.
