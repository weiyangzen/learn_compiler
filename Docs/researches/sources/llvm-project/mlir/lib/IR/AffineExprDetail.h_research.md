# Research: sources/llvm-project/mlir/lib/IR/AffineExprDetail.h

## Purpose
This header defines private storage classes for MLIR affine expressions. It is separated from `AffineExpr.cpp` because `MLIRContext.cpp` needs concrete storage sizes for placement-new allocation through `StorageUniquer`.

## Important APIs/data structures
`AffineExprStorage` is the base storage with `MLIRContext *context` and `AffineExprKind kind`. `AffineBinaryOpExprStorage` stores a kind plus `lhs` and `rhs` affine expressions and keys on `(kind, lhs, rhs)`. `AffineDimExprStorage` stores a dimension or symbol position and keys on `(kind, position)`. `AffineConstantExprStorage` stores an `int64_t` constant and keys on that value.

## Control Flow
Each storage class provides equality against its key and a `construct` method used by `StorageUniquer`. Binary expression construction sets the context from the left-hand expression. Dim/symbol and constant construction fill kind and payload, while the caller-supplied initialization in `AffineExpr.cpp` assigns context for those storage kinds.

## Dependencies
The header depends on `mlir/IR/AffineExpr.h`, `mlir/IR/MLIRContext.h`, and `mlir/Support/StorageUniquer.h`. It lives in `mlir::detail`, making it an implementation detail despite being included across translation units.

## Integration Points
`AffineExpr.cpp` requests these storage classes from `MLIRContext::getAffineUniquer()`. `MLIRContext` needs the definitions for allocator sizing. The public `AffineExpr` wrapper interprets these storage payloads when exposing kind, context, operands, positions, and constants.

## Risks
Storage keys define expression identity, so changing them changes uniquing behavior. Binary storage assumes the left-hand expression has the correct context for the whole expression. Dim/symbol storage leaves context assignment to external initialization; missed initialization would make later context access invalid.

## Test/build signals
Build failures would appear in affine expression construction or MLIRContext allocation if storage layouts diverge from use sites. Runtime tests should indirectly validate uniquing by comparing repeated construction of equal dim, symbol, constant, and binary expressions for equality and stable contexts.
