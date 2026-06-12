# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/Transforms/Transforms.h

## Purpose
Declares reusable EmitC rewrite utilities and pattern population functions.

## Important APIs/Data Structures
APIs are `emitc::createExpression(Operation *, OpBuilder &)`, `populateExpressionPatterns(RewritePatternSet &)`, and `populateWrapFuncInClass(RewritePatternSet &, StringRef)`. They use `ExpressionOp`, `Operation`, `OpBuilder`, and rewrite pattern sets.

## Control Flow
Transform passes call the populate functions to fill rewrite patterns; pattern drivers then create expression wrappers or replace functions with classes/member functions according to the supplied member function name.

## Dependencies
Depends on EmitC IR declarations and MLIR pattern matching.

## Integration Points
Integrated by `FormExpressionsPass` and `WrapFuncInClassPass` implementations and available to custom pipelines.

## Risks
Patterns must respect side effects, symbol visibility, region movement, and dominance. Creating an expression around an unsupported op could produce invalid EmitC IR.

## Test/Build Signals
Build signals are transform implementation compilation. Tests should exercise expression pattern population and function-to-class rewriting with fields and member access.
