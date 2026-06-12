# Research: sources/llvm-project/mlir/lib/Dialect/EmitC/Transforms/FormExpressions.cpp

## Purpose
This file implements the EmitC `FormExpressionsPass`, which wraps eligible C expression interface operations in `emitc.expression` regions and then folds expression trees.

## Important APIs/data structures
`FormExpressionsPass` derives from generated `FormExpressionsPassBase`. It uses `emitc::CExpressionInterface`, `emitc::ExpressionOp`, `createExpression`, `populateExpressionPatterns`, and `applyPatternsGreedily`.

## Control flow
The pass walks the root operation. For each operation implementing `CExpressionInterface`, not already inside an `emitc.expression`, and producing exactly one result, it calls `createExpression` to move the operation into a new expression region. After wrapping, it builds a rewrite pattern set using `populateExpressionPatterns` and applies those patterns greedily to fold nested or redundant expressions. Failure of greedy application signals pass failure.

## Dependencies
The file depends on EmitC IR, EmitC pass declarations, EmitC transform helpers, and the greedy pattern rewrite driver.

## Integration points
The pass is part of the EmitC transform library and prepares EmitC IR for C-style expression emission by structuring operator-like ops as expression regions.

## Risks
The initial walk mutates IR while walking, so eligibility must avoid wrapping already nested expression ops. Only single-result expression interface ops are handled. Greedy folding depends on expression verifier invariants, especially side-effect and address-taking restrictions.

## Test/build signals
The generated pass target builds this file into `MLIREmitCTransforms`. Tests should check wrapping of C operator ops, avoidance of already wrapped ops, preservation of operands/results, and folding of nested expressions.
