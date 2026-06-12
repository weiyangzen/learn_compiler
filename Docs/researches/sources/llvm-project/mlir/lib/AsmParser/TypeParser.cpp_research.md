# Research: sources/llvm-project/mlir/lib/AsmParser/TypeParser.cpp

## Purpose
`TypeParser.cpp` implements MLIR assembly parsing for builtin and extended type syntax. It provides recursive-descent parser methods for function, integer, floating, index, none, complex, tuple, vector, tensor, memref, and dialect-extended types, plus shared dimension-list utilities.

## Important APIs/data structures
- `Parser::parseOptionalType`, `parseType`, `parseNonFunctionType`, `parseFunctionType`, and `parseFunctionResultTypes` form the public parser entry points for type grammar.
- Type-list helpers parse parenthesized and comma-separated lists into `SmallVectorImpl<Type>`.
- Builtin type constructors use `Builder`, `IntegerType`, `Float*Type`, `ComplexType`, `TupleType`, `FunctionType`, `MemRefType`, `RankedTensorType`, `UnrankedTensorType`, and `VectorType`.
- Shape and dimension utilities include `parseDimensionListRanked`, `parseVectorDimensionList`, `parseIntegerInDimensionList`, and `parseXInDimensionList`.
- Memref parsing handles ranked/unranked forms, layout attributes implementing `MemRefLayoutAttrInterface`, and memory-space attributes.
- Tensor parsing optionally validates encodings through `VerifiableTensorEncoding`.

## Control Flow
`parseOptionalType` first checks whether the current token can start a type; if not, it returns no parse result. `parseType` treats a leading `(` as a function type and otherwise delegates to `parseNonFunctionType`. `parseNonFunctionType` switches on token kind, consumes builtin keywords/literals, and dispatches to specialized parsers. Composite parsers consume delimiters, recursively parse element types, validate element legality, and construct checked MLIR types where diagnostics may be emitted.

Dimension parsing is token-sensitive. Ranked tensor/memref shapes accept integer and `?` dimensions, vector dimensions accept static and bracketed scalable dimensions, and `parseXInDimensionList` supports lexed tokens like `xf32` by resetting the lexer pointer so `x` and the following type are parsed separately.

## Dependencies
- Internal parser state and helpers come from `Parser.h`.
- Type construction and validation use MLIR IR headers for affine maps, builtin types, type interfaces, op definitions, tensor encodings, and shaped types.
- Token kinds and token decoding come from `Token`.
- `getChecked` and diagnostic helpers connect syntax errors to source locations.

## Integration Points
The file is central to assembly parsing for operations, attributes, function signatures, shaped types, and dialect type fallbacks. It integrates with attribute parsing for memref layouts/memory spaces and tensor encodings. Extended dialect types enter through `parseExtendedType`, and code completion for dialect types enters through `codeCompleteType`.

## Risks
- Grammar ambiguities around function type starts, tuple syntax, and dimension-list `x` splitting can regress textual compatibility.
- Memref parsing must keep layout before memory space; allowing multiple memory spaces or layouts on unranked memrefs is rejected.
- Tensor encodings are parsed before the final `>` and must be rejected for unranked tensors.
- Integer dimensions reject invalid or overflowing values; hexadecimal forms beginning with `0x` receive special splitting behavior.
- Adding new builtin type keywords requires updates in `TokenKinds.def`, `parseOptionalType`, and `parseNonFunctionType`.

## Test/build signals
Parser unit and lit tests should cover all builtin type grammars, malformed delimiters, invalid element types, integer width limits, tensor encoding verification, memref layout/memory-space ordering, unranked restrictions, scalable vector dimensions, and `xf32`/`0xf32` splitting behavior. Build failures typically surface when new MLIR type APIs or token names drift.
