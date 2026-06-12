# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaOptionalDecompositions.cpp

## Purpose
Defines a pass that applies optional TOSA decomposition patterns. The file currently wires transpose-convolution and depthwise-convolution decomposition population functions into a greedy rewrite pass.

## Important APIs/data structures
- `TosaOptionalDecompositions` is the generated pass adapter.
- It calls `populateTosaDecomposeTransposeConv` and `populateTosaDecomposeDepthwise`.
- Uses `RewritePatternSet` and `applyPatternsGreedily`.

## Control Flow
The pass constructs a pattern set for the current context, populates the two optional decomposition families, and applies them greedily to the current function. Any greedy rewrite failure signals pass failure.

## Dependencies
Depends on TOSA pass declarations, `func::FuncOp`, and the greedy pattern rewrite driver. The actual decomposition logic lives in other TOSA transform sources.

## Integration Points
Can be inserted in pipelines that want to lower high-level convolution variants into simpler TOSA forms before backend lowering or validation. The pass is intentionally small and delegates the actual patterns.

## Risks
The pass only includes two decomposition families, so users may assume more optional decompositions than are actually registered here. Greedy decomposition can alter graph shape in ways that affect later canonicalization and optimization ordering.

## Test/build signals
Tests should confirm both population functions are linked, the pass rewrites supported transpose/depthwise cases, and unsupported functions remain unchanged.
