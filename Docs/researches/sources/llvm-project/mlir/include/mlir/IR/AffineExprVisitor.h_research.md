# Research: sources/llvm-project/mlir/include/mlir/IR/AffineExprVisitor.h

## Purpose

`AffineExprVisitor.h` provides static-dispatch visitor and postorder walker templates for `AffineExpr` trees, plus `SimpleAffineExprFlattener`, which converts affine expressions into flattened sum-of-products form when possible.

## Important APIs/Data Structures

- `AffineExprVisitorBase<SubClass, RetTy>` dispatches `visit` by `AffineExprKind` and provides default visit methods.
- `AffineExprVisitor<SubClass, RetTy>` adds postorder walking and supports both ordinary return types and `WalkResult` interruption.
- A specialization for `LogicalResult` treats failure as walk interruption/failure propagation.
- `SimpleAffineExprFlattener` maintains `operandExprStack`, `numDims`, `numSymbols`, `numLocals`, and `localExprs`.
- Flattener hooks include visits for add, mul, dim, symbol, constant, ceil-div, floor-div, and mod, plus local identifier insertion for affine and semi-affine cases.

## Control Flow

Visitor dispatch switches on expression kind and calls the most specific `visit*Expr` method. Binary operation defaults fall back to `visitAffineBinaryOpExpr`; leaf expressions default to a default-constructed return value.

Postorder walking first descends into binary operands, then visits the parent. For `WalkResult`, interrupted operands stop traversal. For `LogicalResult`, any failed operand or visit returns failure.

`SimpleAffineExprFlattener` uses the postorder visitor so child flattened forms are on `operandExprStack` before a parent is processed. Division and modulo introduce local identifiers when needed, record corresponding local expressions, and simplify coefficients as flattened rows.

## Dependencies

The file depends on `AffineExpr.h`, MLIR support aliases, LLVM `ArrayRef`, `WalkResult`, and `LogicalResult`.

## Integration Points

These visitors are used by affine expression analyses, simplification, affine map flattening, and clients that want expression-kind-specific behavior without virtual calls. The flattener provides a bridge from expression trees to linearized forms consumed by affine analysis and constraint machinery.

## Risks

Custom visitors must inherit with the exact CRTP subclass expected by the static assertions. Return-type handling differs between `void`, `WalkResult`, and `LogicalResult`, so a mismatched expectation can silently change control flow. Flattening may introduce local identifiers and cannot always reduce an expression to only original dimensions and symbols.

## Test/Build Signals

Signals include compiling visitor subclasses for `void`, `WalkResult`, and `LogicalResult`; tests that interrupt/fail walks; flattening tests for add/mul/div/mod simplifications; and reconstruction or simplification tests involving repeated local div/mod expressions.
