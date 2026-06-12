# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/LvlTypeParser.h

## Purpose

`LvlTypeParser.h` declares a focused helper for parsing sparse tensor level types from MLIR assembly. It keeps level-format parsing out of the larger dimension/level map parser.

## Important APIs/data structures

- `class LvlTypeParser` is stateless and default constructible.
- `FailureOr<uint64_t> parseLvlType(AsmParser &parser) const` is the only public method and returns the encoded level type bits.
- `parseProperty()` handles optional property-list entries.
- `parseStructured()` handles integer arguments for structured/n-out-of-m formats.

## Control Flow

The header defines a small parser component intended to be owned by `DimLvlMapParser`. The public method coordinates the private helpers to parse a complete level type. The helpers are private so callers cannot parse partial grammar fragments independently of final validation.

## Dependencies

The header includes MLIR `OpImplementation.h` for `AsmParser`, `ParseResult`, `FailureOr`, and related parser support. It does not include sparse tensor enum declarations directly; those are only needed by the implementation.

## Integration Points

`DimLvlMapParser` owns a `LvlTypeParser` member and calls it for each level specification. This means sparse tensor encoding map parsing and level type parsing evolve together while still keeping their responsibilities separated.

## Risks

The public return type exposes the encoded integer form rather than the semantic `LevelType` wrapper, which makes call-site validation discipline important. Because the parser is stateless, future additions requiring contextual validation, such as constraints based on neighboring levels, should remain in encoding verification rather than this helper.

## Test/build signals

Compilation of the sparse tensor IR detail sources verifies header dependencies. Behavioral signals are attribute parser tests that exercise every accepted level type spelling and reject malformed property or structured suffixes.
