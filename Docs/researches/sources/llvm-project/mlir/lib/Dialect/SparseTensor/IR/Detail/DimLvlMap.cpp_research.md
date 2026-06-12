# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/DimLvlMap.cpp

## Purpose

`DimLvlMap.cpp` implements the compact dimension/level mapping model declared in `DimLvlMap.h`. It provides the runtime behavior for `DimLvlExpr`, `DimSpec`, `LvlSpec`, and `DimLvlMap`: extracting variable uses from affine expressions, validating bound-variable structure, computing printable elision state, and materializing affine maps used by sparse tensor encoding attributes.

## Important APIs/data structures

- `DimLvlExpr::castSymVar()`, `dyn_castSymVar()`, `castDimLvlVar()`, and `dyn_castDimLvlVar()` convert affine symbol/dim expressions into the local `SymVar`, `DimVar`, or `LvlVar` wrappers.
- `DimLvlExpr::unpackBinop()` decomposes affine binary operations into same-kind left/right `DimLvlExpr` wrappers plus the affine operation kind.
- `DimSpec::isValid()` validates a bound dimension variable and, when present, the inverse dimension expression.
- `LvlSpec::isValid()` validates a bound level variable and its level expression.
- `DimLvlMap::isWF()` checks that dimension and level specs are bound in strict rank order and that all referenced variables are in bounds.
- `getDimToLvlMap()` and `getLvlToDimMap()` convert the structured map back into MLIR `AffineMap` objects.

## Control Flow

Construction first stores ranks and spec arrays, then asserts `isWF()` to establish that all later bitset operations are in bounds. It builds a `VarSet` of variables used by non-elided dimension expressions, then visits each level spec to decide whether its level variable can be omitted when printing. If any level variable is referenced by an overt expression, `mustPrintLvlVars` is set so all level variables are forward-declared for unambiguous assembly output.

Validation walks dimension specs in order, expecting `d0`, `d1`, and so on, and then level specs expecting `l0`, `l1`, and so on. Affine map emission simply collects stored affine expressions in spec order. `getLvlToDimMap()` returns a null `AffineMap` when no dimension expression was supplied, leaving inverse inference to sparse tensor encoding parsing.

## Dependencies

This file depends on `DimLvlMap.h`, which in turn depends on `Var.h`, MLIR affine expression types, `SparseTensorDimSliceAttr`, `LevelType`, and `Ranks`. It uses LLVM casting helpers and MLIR `AffineMap` construction.

## Integration Points

The primary consumer is the sparse tensor encoding parser in `SparseTensorDialect.cpp`, through `DimLvlMapParser`. Parsed maps become `SparseTensorEncodingAttr` `dimToLvl`, optional `lvlToDim`, level types, and dimension slices. The elision decisions here affect the attribute printer/parser round trip through `SparseTensorEncodingAttr::print`.

## Risks

The implementation assumes the constructor invariant established by `isWF()` before using `VarSet::add`; bypassing or weakening that check can turn malformed affine references into assertions or undefined behavior. Returning a null inverse map is intentional and drives later inference, so callers must distinguish null from an empty but defined map. Any change to elision rules can alter textual assembly while preserving semantics, which can break FileCheck-based tests.

## Test/build signals

Useful signals include MLIR sparse tensor attribute parse/print round trips, tests with explicit and omitted inverse maps, tests with overtly referenced level variables, and assertion-enabled builds for out-of-order or out-of-rank variable specifications. Build coverage comes through the sparse tensor IR dialect library.
