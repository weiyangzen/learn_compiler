# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorStep.cpp

## Purpose
This file lowers fixed-width `vector.step` into an `arith.constant` vector containing lane indices.

## Important APIs/data structures
The only pattern is `StepToArithConstantOpRewrite`, registered by `populateVectorStepLoweringPatterns`. It creates `APInt` lane indices and a `DenseElementsAttr` of the original vector type.

## Control Flow
The pattern checks that the result vector is not scalable, computes the total fixed element count, maps each element ordinal to a 64-bit integer attribute, and replaces `vector.step` with an `arith::ConstantOp`. Scalable vector steps fail so a later target-specific or scalable-aware lowering can handle them.

## Dependencies
Dependencies include Arith, Vector IR, Vector lowering declarations, and pattern rewriting.

## Integration Points
This lowering is used by Vector lowering pipelines and transform ops that need to eliminate `vector.step` before lowering to lower-level dialects.

## Risks
The generated constant uses linear element ordinals in vector storage order and assumes a fixed number of elements. Scalable vectors are intentionally unsupported because the runtime lane count depends on vscale.

## Test/build signals
Tests should cover fixed 1-D and higher-rank vector steps, element ordering, integer attribute width expectations, and failure/no-rewrite for scalable vectors.
