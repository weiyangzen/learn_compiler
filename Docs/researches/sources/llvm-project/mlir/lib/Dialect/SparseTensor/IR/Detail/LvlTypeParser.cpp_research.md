# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/LvlTypeParser.cpp

## Purpose

`LvlTypeParser.cpp` implements parsing for sparse tensor `LevelType` assembly fragments. It recognizes base level formats, optional non-default properties, and the structured `n_out_of_m` form, returning the encoded `uint64_t` bit representation used by `LevelType`.

## Important APIs/data structures

- `LvlTypeParser::parseLvlType()` parses a base keyword and optional suffixes, validates the final `LevelType`, and returns the raw encoded bits.
- `parseProperty()` parses individual level properties such as `nonunique`, `nonordered`, and `soa` through `toPropString`.
- `parseStructured()` parses non-negative integers for `structured[n, m]`.
- The implementation uses `LevelFormat`, `LevelPropNonDefault`, `nToBits()`, `mToBits()`, `getM()`, and `isValidLT()` from sparse tensor enum utilities.

## Control Flow

Parsing begins by requiring a base keyword. If the base is `structured`, the parser accepts an optional square-bracket list and requires exactly two sizes with `n <= m`. It then parses an optional parenthesized property list and ORs each property into the bitset. Finally, it maps the base keyword to the appropriate `LevelFormat` bits, adds structured `n` and `m` bits when needed, and rejects combinations that `isValidLT()` says are unsupported.

## Dependencies

The implementation includes `LvlTypeParser.h` and `mlir/Dialect/SparseTensor/IR/Enums.h`. It depends on MLIR `AsmParser` keyword/integer parsing, `SmallVector`, `FailureOr`, and sparse tensor enum helpers.

## Integration Points

`DimLvlMapParser::parseLvlSpec()` calls this parser after the `:` in each level spec. The returned value is cast to `LevelType` and stored in `LvlSpec`, eventually becoming the `lvlTypes` array in `SparseTensorEncodingAttr`.

## Risks

The parser returns raw `uint64_t` rather than `LevelType`, so callers must cast only after success. Structured format validation is split between local size checks and the global `isValidLT()` check; adding new properties or formats requires keeping both layers coherent. The textual base keywords here must match printer output from the enum utilities or parse/print round trips will fail.

## Test/build signals

Tests should cover dense, batch, compressed, loose compressed, singleton, structured `n,m`, supported property combinations, unsupported property combinations, bad keywords, negative structured sizes, wrong structured arity, and `n > m`. Build signals come through sparse tensor encoding attribute parsing.
