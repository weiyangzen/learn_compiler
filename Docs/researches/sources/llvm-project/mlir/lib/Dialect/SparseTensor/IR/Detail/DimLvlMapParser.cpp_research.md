# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/DimLvlMapParser.cpp

## Purpose

`DimLvlMapParser.cpp` implements the custom parser for sparse tensor dimension/level maps used inside `SparseTensorEncodingAttr`. It handles symbol declarations, optional level-variable forward declarations, dimension specs with optional inverse expressions and slices, level specs with level types, and final unbound-variable diagnostics.

## Important APIs/data structures

- `parseDimLvlMap()` is the top-level entry point returning `FailureOr<DimLvlMap>`.
- `parseVar()`, `parseVarUsage()`, `parseVarBinding()`, and `parseOptionalVarBinding()` mediate all variable creation, use, and binding through `VarEnv`.
- `bindVar()` assigns a `Var::Num` and records the corresponding affine dim or symbol expression in `dimsAndSymbols` and/or `lvlsAndSymbols`.
- `parseSymbolBindingList()` parses optional `[s0, ...]`.
- `parseLvlVarBindingList()` parses optional `{l0, ...}`.
- `parseDimSpecList()` and `parseDimSpec()` parse the dimension side.
- `parseLvlSpecList()`, `parseLvlVarBinding()`, and `parseLvlSpec()` parse the level side and its `LevelType`.

## Control Flow

The top-level parser proceeds in fixed order: optional symbol bindings, optional level-variable forward declarations, parenthesized dimension specs, `->`, and parenthesized level specs. After parsing both sides, it asks `VarEnv` to emit an error for any variable that was used but never bound, then constructs `DimLvlMap`.

Variable parsing is policy-driven. Bindings use `Policy::Must` unless they refer to a forward-declared variable; uses either require a known name or create a currently unbound name. Binding a symbol makes it visible to both dimension and level affine parsing. Binding a dimension variable makes it visible to level expressions, and binding a level variable makes it visible to dimension expressions.

Level specs have two supported modes. Without forward declarations, each level spec gets an unnamed level variable in order. With forward declarations, every spec must bind the matching declared level variable and must appear in the same order, otherwise a targeted ordering diagnostic is emitted.

## Dependencies

The implementation depends on `DimLvlMapParser.h`, `DimLvlMap.h`, `LvlTypeParser`, `VarEnv`, MLIR `AsmParser` affine parsing, sparse tensor slice attributes, and MLIR diagnostic/location APIs.

## Integration Points

`SparseTensorEncodingAttr::parse` creates `DimLvlMapParser` when it sees the `map = ...` dictionary entry. The parsed result feeds `lvlTypes`, `dimSlices`, `dimToLvl`, and optional `lvlToDim`. The level type sub-parser connects this map grammar to sparse tensor level format/property parsing.

## Risks

The parser maintains incremental affine symbol tables to avoid repeated reconstruction; missed updates in `bindVar()` would make later affine expressions reject valid variables or accept variables in the wrong namespace. The forward-declared level-variable mode intentionally parses a binding as a use in `parseLvlVarBinding()`, which is operationally correct but semantically non-obvious. Diagnostics rely on saved `SMLoc` values; moving location capture can degrade error quality.

## Test/build signals

Relevant tests include sparse tensor encoding syntax with symbols, explicit level declarations, omitted level names, inverse maps, dimension slices, level-order mismatches, unbound variables, duplicate definitions, and unknown level types. Build signals come from the sparse tensor IR dialect compilation and generated attribute parser references.
