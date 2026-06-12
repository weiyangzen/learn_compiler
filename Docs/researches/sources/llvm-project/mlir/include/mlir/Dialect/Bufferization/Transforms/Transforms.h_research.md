# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/Transforms.h

## Purpose
Declares reusable bufferization transformation utilities that are not themselves pass declarations.

## Important APIs/Data Structures
Important APIs are `eliminateEmptyTensors` overloads, `ControlBuildSubsetExtractionFn`, `buildSubsetExtraction`, `hoistBuffersFromLoops`, `insertTensorCopies` overloads, and `populateEmptyTensorToAllocTensorPattern`. They operate on `Operation`, `RewriterBase`, `OneShotAnalysisState`, `AnalysisState`, `BufferizationState`, `BufferizationStatistics`, `SubsetInsertionOpInterface`, and `tensor::EmptyOp`.

## Control Flow
The declared utilities are invoked by pass implementations or custom pipelines. Empty tensor elimination traces reverse use-def chains from subset insertion ops, optional callbacks build legal extraction replacements, copy insertion uses analysis state to resolve conflicts, and pattern population feeds greedy rewrite drivers.

## Dependencies
Includes one-shot analysis declarations, tensor IR, core operation support, and subset interfaces.

## Integration Points
Integrated with bufferization passes such as empty-tensor elimination, loop hoisting, one-shot bufferize copy insertion, and empty-to-alloc-tensor lowering.

## Risks
Dominance and aliasing are the main hazards. Replacing `tensor.empty` with destination subsets is only correct when the replacement dominates users and preserves slice semantics. Copy insertion must match analysis results or later bufferization can introduce RaW conflicts.

## Test/Build Signals
Build coverage is header compilation against transform implementations. Tests should exercise subset insertion elimination, loop allocation hoisting, conflict-triggered copy insertion, and pattern-driven `tensor.empty` conversion.
