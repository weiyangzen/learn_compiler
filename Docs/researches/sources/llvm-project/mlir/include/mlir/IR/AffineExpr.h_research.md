# Research: sources/llvm-project/mlir/include/mlir/IR/AffineExpr.h

## Purpose

`AffineExpr.h` declares MLIR's immutable, uniqued affine expression value type and its derived expression wrappers. Affine expressions model affine combinations of dimensions and symbols, including constant division and modulo forms used by affine maps, integer sets, and related analyses.

## Important APIs/Data Structures

- `AffineExprKind` identifies add, multiply, modulo, floor-div, ceil-div, constant, dimension, and symbol expressions.
- `AffineExpr` is a pointer-like wrapper over `detail::AffineExprStorage` with printing, context access, classification, replacement, walking, shifting, arithmetic operators, and map composition.
- Derived wrappers are `AffineBinaryOpExpr`, `AffineDimExpr`, `AffineSymbolExpr`, and `AffineConstantExpr`.
- Factory functions include `getAffineDimExpr`, `getAffineSymbolExpr`, `getAffineConstantExpr`, `getAffineConstantExprs`, `getAffineBinaryOpExpr`, and `getAffineExprFromFlatForm`.
- Utility APIs include `simplifyAffineExpr`, `bindDims`, `bindSymbols`, and `getBoundForAffineExpr`.

## Control Flow

Clients construct expressions through factory functions or operator overloads. Expression nodes are immutable and uniqued in an `MLIRContext`; combining expressions returns canonicalized expression wrappers. Replacement APIs walk the expression tree and rebuild changed subexpressions, while `walk` traverses all nodes in postorder and can optionally be interrupted through `WalkResult`.

Composition substitutes affine map results for dimension identifiers. Bound inference handles simple sum-of-products forms using provided constant lower and upper bounds and declines expressions involving division, modulo, or semi-affine constructs.

## Dependencies

The header depends on MLIR visitors, support aliases, `MLIRContext`, `AffineMap`, and LLVM DenseMap/hash/casting support. It also provides LLVM `DenseMapInfo` and `CastInfo` specializations so expressions behave like pointer-valued immutable handles.

## Integration Points

`AffineExpr` is the building block for `AffineMap`, `IntegerSet`, affine dialect operations, canonicalization, shape/index analysis, and generated code that needs symbolic index arithmetic. Opaque pointer helpers support C API interop.

## Risks

Validity rules for affine and semi-affine operators are partly semantic: for example, some right-hand sides must be constants or positive symbolic expressions. Pointer identity drives equality and hashing, so expressions must come from the same context/uniquer to compare as expected. Dense replacement requires replacements for every referenced dimension or symbol.

## Test/Build Signals

Signals include parser/printer round trips, expression canonicalization tests, replacement and shifting tests, `AffineMap` composition tests, DenseMap/cast coverage, and bound-inference tests for both supported linear forms and unsupported division/modulo forms.
