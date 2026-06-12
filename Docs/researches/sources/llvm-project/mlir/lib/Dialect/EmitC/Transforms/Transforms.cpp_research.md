# Research: sources/llvm-project/mlir/lib/Dialect/EmitC/Transforms/Transforms.cpp

## Purpose
This file provides reusable EmitC transform helpers and expression folding patterns used by EmitC passes.

## Important APIs/data structures
The main public APIs are `emitc::createExpression` and `emitc::populateExpressionPatterns`. The key local pattern is `FoldExpressionOp`, an `OpRewritePattern<ExpressionOp>`.

## Control flow
`createExpression` creates a new `emitc.expression` after a single-result C expression op, replaces the original result uses with the expression result, creates an expression body with arguments corresponding to operands, clones the original op into that body with operands remapped to block arguments, erases the original op, and yields the cloned result. `FoldExpressionOp` looks for an operand that is itself an expression, has one use, has no side effects, and is not address-taken by `emitc.apply &`. It then creates a combined expression with deduplicated operands, clones the selected operand expression first, maps its result into the outer expression, clones the outer expression body, replaces the outer expression, and erases the folded inner expression.

## Dependencies
The file depends on EmitC IR, IR mapping, pattern rewriting, locations, and LLVM set/vector utilities.

## Integration points
`FormExpressionsPass` calls both public APIs. Other EmitC transformations can use `createExpression` to normalize C expression interface ops and `populateExpressionPatterns` to get canonicalization plus cross-expression folding.

## Risks
Folding must not duplicate side effects or expressions whose result address is taken. Operand mapping across two expression bodies is delicate; incorrect mapping could clone operations with wrong values. The pattern assumes expression root ops have exactly one result, matching verifier constraints.

## Test/build signals
The file builds into `MLIREmitCTransforms`. Tests should cover expression creation, nested expression folding, rejection when address-taking occurs, rejection for side-effecting expressions, and operand deduplication interaction with canonicalization.
