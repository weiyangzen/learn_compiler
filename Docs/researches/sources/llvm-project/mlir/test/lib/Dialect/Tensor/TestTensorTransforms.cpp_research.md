# Research: sources/llvm-project/mlir/test/lib/Dialect/Tensor/TestTensorTransforms.cpp

## Purpose
This file defines the `test-tensor-transform-patterns` pass used by MLIR tests to exercise tensor transform rewrite patterns and a transform-dialect tracking-listener helper. It is test infrastructure, not a production optimization pipeline: every behavior is enabled by a pass option so individual lit tests can select one pattern family.

## Important APIs/data structures
The main type is `TestTensorTransforms`, a `PassWrapper<TestTensorTransforms, OperationPass<>>`. It exposes boolean options for folding constant `tensor.extract_slice`, merging insert/extract slices, rewriting extract-slice-from-collapse-shape, dropping redundant insert-slice rank expansions, reassociative reshape folding, expand-shape bubbling, folding extract-from-collapse-shape, choosing `scf.forall` via `use-foreach`, and testing a tracking listener.

The rewrite helpers include `RewriteExtractSliceFromCollapseShapeBase` and two concrete implementations, one emitting an `scf::LoopNest` and one emitting `scf::ForallOp` plus `tensor::ParallelInsertSliceOp`. `DummyTrackingListener` exposes `transform::TrackingListener::findReplacementOp` for tests.

## Control flow
`runOnOperation` checks each option and invokes the corresponding static helper. Most helpers create a `RewritePatternSet`, populate it with Tensor dialect utilities, and run `applyPatternsGreedily`. The collapse/extract rewrite matches a `tensor.extract_slice` whose source is `tensor.collapse_shape`, optionally simplifies the collapse with a rank-reducing slice, reifies output shapes, builds a `tensor.empty`, computes `ExtractSliceFromCollapseHelper`, and replaces the extract with either a loop-nest result or a forall result.

The tracking-listener test walks the root operation to find exactly one op marked `replaced`, then one replacement value per result using `replacement_N` integer attributes. It builds a synthetic `transform::NamedSequenceOp`, instantiates `DummyTrackingListener`, and emits a remark on the replacement op.

## Dependencies
The file depends on Arith, Linalg, SCF, Tensor, Transform dialect APIs, Tensor transform utilities, `Pass`, and the greedy rewrite driver. The pass declares dependent dialects for Arith, SCF, Linalg, and Transform.

## Integration points
`mlir::test::registerTestTensorTransforms` registers the pass. Tests invoke it through MLIR pass registration and pass options. Pattern behavior integrates with the Tensor transform utility library, while listener testing integrates with transform-dialect tracking internals.

## Risks
Most helpers ignore the `applyPatternsGreedily` result, so failed convergence is not surfaced except for the collapse/extract rewrite and tracking-listener test. The custom collapse/extract rewrite assumes result-shape reification and helper parameter construction succeed. The tracking-listener protocol is attribute-name-sensitive and requires replacement attributes to cover every result exactly once.

## Test/build signals
Build success requires the Tensor test library to link against Tensor, SCF, Linalg, Arith, Transform, Pass, and TransformUtils components. Runtime signals are lit tests that run `-test-tensor-transform-patterns` with individual options and FileCheck rewritten IR or emitted diagnostics/remarks.
