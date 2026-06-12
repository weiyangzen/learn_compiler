# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/DimLvlMapParser.h

## Purpose

`DimLvlMapParser.h` declares the parser object for sparse tensor encoding dimension/level map syntax. It documents the accepted grammar shape and centralizes parser state required to translate assembly text into a `DimLvlMap`.

## Important APIs/data structures

- `DimLvlMapParser(AsmParser &parser)` stores the MLIR parser used for diagnostics, attributes, affine expressions, and punctuation.
- `parseDimLvlMap()` is the public entry point.
- Private variable helpers declare the binding/use policy surface around `VarEnv`.
- Private spec-list helpers split the grammar into symbol, level declaration, dimension spec, and level spec phases.
- Members include `LvlTypeParser lvlTypeParser`, `VarEnv env`, cached `dimsAndSymbols` and `lvlsAndSymbols` affine name tables, and accumulating `SmallVector<DimSpec>`/`SmallVector<LvlSpec>` results.

## Control Flow

The class is stateful for a single parse. As declarations and bindings are parsed, `VarEnv` assigns logical variables and the cached affine lookup vectors grow in lockstep. Dimension expressions are parsed against visible level variables plus symbols; level expressions are parsed against visible dimension variables plus symbols. Once all lists are parsed, `parseDimLvlMap()` returns a complete structured map.

## Dependencies

This header depends on `DimLvlMap.h`, `LvlTypeParser.h`, MLIR `AsmParser`, `FailureOr`, `ParseResult`, `SmallVector`, and the local variable environment types. It intentionally exposes only the single top-level parse method to callers.

## Integration Points

The parser is used by `SparseTensorEncodingAttr::parse` in `SparseTensorDialect.cpp`. Its output becomes part of `SparseTensorEncodingAttr` construction and verification. It also depends on `LvlTypeParser` for the `: dense`, `: compressed(...)`, and related level-type suffixes in level specs.

## Risks

Because the class stores mutable parse state, instances should not be reused for multiple maps. The cached affine symbol tables encode which variables are in scope at each point; incorrect use of the lower-level private helpers can violate dimension-versus-level direction rules. The grammar currently supports only the two level-variable modes described in the implementation, so future mixed explicit/implicit syntax would require careful redesign.

## Test/build signals

Useful build signals are successful sparse tensor dialect compilation and generated attribute parser linkage. Test signals are parse/print round trips for all documented grammar simplifications, plus negative tests for bad variable declarations, ordering mismatches, malformed slices, and malformed level type suffixes.
