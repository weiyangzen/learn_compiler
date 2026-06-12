# Research: sources/llvm-project/mlir/test/python/ir/affine_expr.py

## Purpose

`affine_expr.py` tests Python bindings for MLIR affine expression classes, constructors, operators, casting, composition, hashing, simplification, and capsule interop.

## Important APIs/Data Structures

Important APIs include `AffineExpr`, `AffineConstantExpr`, `AffineDimExpr`, `AffineSymbolExpr`, `AffineBinaryExpr`, `AffineAddExpr`, `AffineMulExpr`, `AffineModExpr`, `AffineFloorDivExpr`, `AffineCeilDivExpr`, `AffineMap`, `_CAPIPtr`, `_CAPICreate`, Python arithmetic operators, `shift_dims`, `shift_symbols`, `simplify`, `compose`, and `hash`.

## Control Flow

The shared `run` harness creates a context, invokes each test, triggers garbage collection, and asserts no live contexts remain. Tests build expressions, compare equality and context identity, inspect class hierarchy and `isinstance`, compose expressions with maps, check hashes, shift dimensions/symbols, simplify expressions, and downcast parsed expressions.

## Dependencies

Dependencies are `gc` and `mlir.ir` affine expression/map bindings.

## Integration Points

The file validates the low-level Python API that other affine map and dialect-builder tests rely on when constructing indexing expressions.

## Risks

Affine objects are context-owned; capsule lifetime and context leak behavior are important. Operator overloads must preserve affine semantics and type-specific downcasts. Hash/equality behavior must stay stable within a context.

## Test/Build Signals

The `%PYTHON | FileCheck` run validates printed expressions, class/cast diagnostics, simplification output, hash equality assertions, and context leak assertions.
