# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/DecomposeLinalgOps.cpp

## Purpose

`DecomposeLinalgOps.cpp` decomposes multi-statement `linalg.generic` bodies into two generic operations: one for the first scalar statement and one for the residual computation. This exposes intermediate scalar results as tensor results of the first generic, enabling later cleanup, fusion, specialization, or operand/result pruning.

The decomposition is currently limited to pure tensor `linalg.generic` operations with all-parallel loops and permutation output indexing maps.

## Important APIs/data structures

- `DecomposeLinalgOp` is the `OpRewritePattern<GenericOp>` that performs the split.
- `getGenericOpLoopRange()` computes the loop-domain shape by composing the op's shapes-to-loops map with operand dimensions.
- `getZero()` materializes zero constants for integer, index, or float scalar types.
- `createPeeledGenericOp()` builds the first generic around the first scalar operation and adds extra outputs for that operation's results.
- `createResidualGenericOp()` builds the second generic using original inputs plus peeled extra results as new inputs.
- `populateDecomposeLinalgOpsPattern()` registers the decomposition pattern and optionally unused operand/result cleanup patterns.

## Control Flow

The matcher first rejects non-parallel generics, non-tensor semantics, output operands whose indexing maps are not permutations, bodies with fewer than three operations including yield, and first scalar operations with non-int/index/float result types.

`createPeeledGenericOp()` inspects the first body operation. For each of its results, if that scalar result is yielded by the original generic, it reuses the matching original output operand, result type, and result indexing map. Otherwise it creates a new `tensor.empty` over the generic loop domain and uses an identity map. The peeled generic initially has an empty body and result types covering original results plus extra peeled results.

`createResidualGenericOp()` appends the peeled extra results to the residual generic's inputs and adds their indexing maps before the original output maps. The original region operations are then split: the first scalar operation moves to the peeled body, and the rest of the original body, including the yield, moves to the residual body.

The peeled generic yields either the original yielded peeled values or zero placeholders for original results not produced by the peeled operation, followed by all peeled scalar operation results. Block arguments are remapped in both new bodies. Uses of peeled scalar results inside the residual body are replaced by the new block arguments corresponding to the extra inputs. Original op results are replaced by either peeled results or residual results depending on what the original yield returned.

## Dependencies

- Linalg `GenericOp`, `YieldOp`, indexing maps, DPS operand/result helpers, and loop-domain utilities.
- Tensor `EmptyOp` for intermediate tensor destinations.
- Affine utility `makeComposedFoldedMultiResultAffineApply` for loop range computation.
- Arith constants for zero placeholders.
- Optional cleanup through `populateEraseUnusedOperandsAndResultsPatterns`.

## Integration Points

- `populateDecomposeLinalgOpsPattern` is the exported pattern population API.
- The optional cleanup flag integrates the decomposition with dead operand/result elimination so placeholder original outputs and unused inputs can be removed after splitting.
- The split generics preserve iterator types and indexing map semantics, allowing existing Linalg generic downstream passes to operate on the simpler bodies.
- Intermediate tensor results created for peeled scalar values become ordinary SSA values available to canonicalization and fusion.

## Risks

- Only the first scalar operation is peeled per application. Repeated greedy application is needed to fully split long bodies.
- Zero placeholders are inserted for original yielded values not produced by the peeled op. Cleanup patterns are expected to remove dead placeholders; without cleanup, extra work or confusing IR can remain.
- The transformation assumes scalar result types are int/index/float so `getZero()` can materialize placeholders.
- Buffer semantics are not supported because allocating intermediates for memrefs would require additional policy.
- Correct remapping of block arguments and peeled scalar uses is delicate; mistakes can leave uses in the wrong region or change data dependencies.

## Test/build signals

- Build signal is inclusion in `MLIRLinalgTransforms`.
- Positive tests should split a generic with at least two scalar body operations and verify the first operation moves to a peeled generic while the rest remains in a residual generic.
- Tests should cover peeled results that are directly yielded and peeled results used only by residual operations.
- Negative tests should cover reductions/non-parallel iterators, memref or mixed semantics, non-permutation output maps, too-short bodies, and unsupported scalar result types.
- With `removeDeadArgsAndResults=true`, tests should verify unused placeholder operands/results are pruned by the added cleanup patterns.
