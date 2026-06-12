# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/ElementwiseOpFusion.cpp

## Purpose
This file implements tensor-oriented Linalg elementwise fusion and related shape-folding cleanup patterns. It fuses producer `linalg.generic` ops into consumer generics, folds reshape and pad operations through Linalg ops by expanding or collapsing iteration spaces, collapses Linalg dimensions under caller control, folds scalar/splat constants and fills into generics, and removes unnecessary output dependencies.

## Important APIs/data structures
Public transformation APIs include `areElementwiseOpsFusable`, `getPreservedProducerResults`, `fuseElementwiseOps`, `isDimSequencePreserved`, `areDimSequencesPreserved`, and `collapseOpIterationDims`. Pattern population APIs are `populateFoldReshapeOpsByExpansionPatterns`, `populateFoldReshapeOpsByCollapsingPatterns`, `populateElementwiseOpsFusionPatterns`, and `populateCollapseDimensions`.

Core result/state structures include `ElementwiseOpFusionResult`, `CollapseResult`, `ExpansionInfo`, `CollapsingInfo`, and local `PadDimInfo`. Important pattern classes include `FuseElementwiseOps`, reshape/pad folding patterns for expansion and collapsing, `CollapseLinalgDimensions`, `FoldScalarOrSplatConstant`, `RemoveOutsDependency`, and `FoldFillWithGenericOp`.

Control hooks are supplied by `ControlFusionFn` and `GetCollapsableDimensionsFn`, letting callers decide profitability or legality beyond structural checks.

## Control Flow
Generic producer-consumer fusion starts with `areElementwiseOpsFusable`. It requires a `GenericOp` producer and consumer, a ranked tensor input operand, pure tensor semantics for the producer, all-parallel producer loops, an input operand use in the consumer, compatible consumer indexing map rank, and a permutation result map on the producer. Reduction consumers get extra coverage checks to ensure loop bounds remain computable after fusion.

`fuseElementwiseOps` computes preserved producer results, builds a new operand and indexing-map list by splicing producer inputs into the consumer input position, appends preserved producer outputs and all consumer outputs, creates a fused `GenericOp`, verifies shape-to-loop computability, and builds a fused region. Region construction clones producer operations, remaps producer `linalg.index` through an affine map from consumer loops to producer loops, substitutes the producer yield value for the fused consumer block argument, clones consumer operations, and yields preserved producer plus consumer results.

Reshape folding by expansion increases the Linalg iteration rank to match an expanded tensor shape. `ExpansionInfo` maps original loop dimensions to expanded dimensions and shapes, rewrites indexing maps, reshapes non-fused operands and outputs as needed, updates `linalg.index` uses by linearizing expanded indices, and creates either specialized expanded ops such as transpose/fill/copy or a new `linalg.generic`.

Reshape folding by collapsing does the opposite. It determines collapsible iteration-space dimension groups from tensor reassociations and projected-permutation maps, checks iterator-type compatibility and preserved dimension sequences, builds collapsed operands/results with tensor or memref collapse-shape ops, rewrites indexing maps and iterator types, reconstructs original index values with div/rem in the collapsed region, and expands results back to original types when required.

Pad folding follows the same expansion/collapsing split. It computes new padding metadata only when padding is constant and padding does not cross dimensions that cannot be represented by a simple `tensor.pad`.

The pass `LinalgElementwiseOpFusionPass` is a testing-oriented greedy driver. It adds elementwise fusion, reshape expansion, bubble-up expand-shape, canonicalization, and constant-folding patterns, then applies them top-down.

## Dependencies
The file depends on Linalg passes, affine, arith, Linalg IR and transform declarations, sparse tensor IR, tensor transform utilities, affine maps/expressions, matchers, pattern matching, greedy rewrite driver, region utilities, and LLVM small-vector helpers. It also calls cleanup and canonicalization APIs from related Linalg and tensor transform code.

## Integration Points
This is a major pattern provider for Linalg tensor fusion pipelines. Its exported population functions are consumed by test passes and by higher-level transform configurations that want elementwise fusion, reshape folding, or dimension collapse. It explicitly calls `populateEraseUnusedOperandsAndResultsPatterns` as cleanup after fusion and cooperates with tensor expand/collapse canonicalization.

## Risks
Many rewrites require projected permutations, pure tensor semantics, constant padding, static or computable shapes, and loop-bound computability after operands are removed. Index-semantics rewriting is subtle: expansion linearizes expanded indices, while collapsing reconstructs original multidimensional indices with arithmetic. Some paths support only `GenericOp`, while others handle generic plus selected named Linalg ops. The testing pass is marked as opinionated and slated for deprecation because profitability depends on caller-controlled cost models.

## Test/build signals
Tests should cover simple elementwise producer-consumer fusion, fusion with preserved producer results, reduction consumers that need loop-bound coverage, producer `linalg.index` remapping, reshape folding by expansion and collapsing, pad/reshape folding in both directions, explicit dimension collapse for `GenericOp` and `CopyOp`, scalar/splat constant folding, fill folding, sparse-output dependency preservation, and cleanup of dead operands/results. Negative tests should cover non-permutation maps, memref producer fusion, unsupported pad regions, incompatible reassociations, non-canonical loop ranges for collapse, and cases where shape-to-loop maps become non-invertible.
