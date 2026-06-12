# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/EmptyTensorElimination.cpp

## Purpose
This transform removes `tensor.empty` uses when the empty tensor is only a placeholder for a subset insertion destination and can be replaced by a subset extracted from the insertion operation. The goal is to avoid allocating buffers for empty tensors that will be fully populated by later in-place subset writes.

## Important APIs/data structures
The main APIs are `buildSubsetExtraction`, `eliminateEmptyTensors(RewriterBase &, Operation *, OneShotAnalysisState &, ControlBuildSubsetExtractionFn)`, and the convenience overload that creates and runs one-shot analysis. The pass wrapper is `EmptyTensorElimination`. It relies on `SubsetInsertionOpInterface`, `tensor::EmptyOp`, `OneShotAnalysisState`, `TraversalConfig`, `DominanceInfo`, and `moveValueDefinitions`.

## Control Flow
For every `SubsetInsertionOpInterface`, the transform checks that the source operand bufferizes in-place. It then walks the reverse SSA use-def chain, following only equivalent values of the same type or static/dynamic casts, to find `tensor.empty` leaves. For each candidate empty tensor, it identifies the exact use to replace, asks the subset insertion op to build a subset extraction, inserts casts if only static/dynamic shape details differ, replaces that single use, and resets analysis caches.

`buildSubsetExtraction` first tries to find an insertion point dominated by all needed values and dominating the user. If none exists, it attempts to move needed value definitions before the user, then emits the extraction.

## Dependencies
The file depends on BufferizableOpInterface, Bufferization dialect ops, One-Shot analysis/module analysis, Tensor dialect, dominance analysis, `SubsetOpInterface`, and region utility movement helpers.

## Integration Points
This transform plugs into bufferization before final tensor-to-buffer lowering. It uses one-shot analysis to determine in-place opportunities and relies on subset insertion operations implementing extraction-building hooks.

## Risks
The rewrite is intentionally conservative: it does not support slices/reshapes beyond same-type or static/dynamic casts. Moving value definitions can fail. Replacement is skipped when element types differ or when the extraction would recreate the same empty tensor. Cache resets are required after each mutation.

## Test/build signals
Tests should exercise in-place and out-of-place subset insertions, dominance-sensitive insertion points, dynamic/static tensor casts, failed movement of needed values, module-level function-boundary analysis, and no-op behavior when subset extraction cannot be built.
