# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/DimLvlMap.h

## Purpose

`DimLvlMap.h` defines the structured in-memory representation for sparse tensor dimension-to-level maps. It wraps MLIR affine expressions with dimension/level direction, records full dimension and level specifications, and exposes helpers for validation, printing decisions, level types, slices, and affine-map reconstruction.

## Important APIs/data structures

- `ExprKind` distinguishes dimension expressions from level expressions.
- `getVarKindAllowedInExpr()` encodes the invariant that dimension expressions may reference level variables, while level expressions may reference dimension variables.
- `DimLvlExpr` stores `ExprKind` plus an `AffineExpr`, with RTTI-style `isa`, `cast`, and `dyn_cast` helpers.
- `DimExpr` and `LvlExpr` are zero-cost typed wrappers over `DimLvlExpr`.
- `DimSpec` models `dimVar = dimExpr : dimSlice`, with nullable expressions for inferred inverse maps and optional `SparseTensorDimSliceAttr`.
- `LvlSpec` models `lvlVar = lvlExpr : lvlType`; level expressions and concrete `LevelType` values are required.
- `DimLvlMap` owns symbol rank, ordered dimension specs, ordered level specs, and the `mustPrintLvlVars` flag.

## Control Flow

The header establishes a two-sided map model. Level specs always define the forward dimension-to-level map, while dimension specs optionally define the inverse level-to-dimension map. Construction of `DimLvlMap` completes derived print metadata and asserts well-formedness. Consumers can query ranks, slices, level types, elision state, and reconstructed affine maps without re-parsing the attribute text.

`DimLvlExpr` delegates affine-expression details to MLIR but controls which variable kind is legal based on direction. The spec classes expose mutators only for parser/construction-time completion, such as filling an absent dimension expression and setting elision flags.

## Dependencies

The header includes `Var.h`, sparse tensor IR declarations, MLIR affine expression types, and LLVM forward-compatibility helpers. Its types depend on `LevelType`, `SparseTensorDimSliceAttr`, `AffineMap`, `AffineExpr`, and the local `Ranks`, `Var`, `DimVar`, `LvlVar`, and `SymVar` classes.

## Integration Points

`DimLvlMapParser` constructs these objects during `SparseTensorEncodingAttr` parsing. `SparseTensorDialect.cpp` consumes `DimLvlMap` to populate encoding attributes. The `DimExpr`/`LvlExpr` wrappers share the same affine-expression conventions used by MLIR assembly parsing and printing.

## Risks

The design relies on zero-cost wrapper invariants enforced by `static_assert(IsZeroCostAbstraction<...>)`; adding non-trivial state can affect ABI and `SmallVector` behavior. Null `DimExpr` is allowed only for dimension specs before inverse inference, whereas `LvlSpec` requires non-null expressions. The direction-dependent variable-kind rule is subtle and easy to invert in new parser or printer code.

## Test/build signals

Build signals include successful compilation of the sparse tensor IR library and generated dialect code using these declarations. Test signals include attribute parsing for identity, permutation, blocked, sliced, symbol-bearing, explicit-level-variable, and inverse-elided encodings.
