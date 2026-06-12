# Research: sources/llvm-project/mlir/lib/AsmParser/AsmParserImpl.h

## Purpose
`AsmParserImpl.h` defines a templated adapter, `mlir::detail::AsmParserImpl<BaseT>`, that implements the common `AsmParser`, `OpAsmParser`, and `DialectAsmParser` surface by forwarding parser operations to the internal `Parser`. It is the bridge between dialect/custom operation parser callbacks and the shared MLIR textual parser implementation.

## Important APIs/data structures
- `AsmParserImpl<BaseT>` inherits from the parser interface type and stores `SMLoc nameLoc`, `Parser &parser`, and `bool emittedError`.
- Token APIs cover required and optional punctuation parsing (`parseArrow`, `parseLBrace`, `parseColon`, `parseComma`, `parseLess`, `parseGreater`, `parseLParen`, `parseLSquare`, `parseQuestion`, `parseSlash`, `parseStar`, `parsePlus`, `parseMinus`, `parseVerticalBar`, and variants).
- Scalar helpers include `parseOptionalString`, `parseBase64Bytes`, `parseFloat`, `parseOptionalInteger`, and `parseOptionalDecimalInteger`.
- Keyword helpers support exact keywords, optional keywords, allowed keyword sets, strings from allowed sets, and keyword-or-string parsing.
- Attribute/type APIs forward to generic parser functions: `parseAttribute`, `parseOptionalAttribute`, `parseOptionalAttrDict`, `parseAffineMap`, `parseAffineExpr`, `parseIntegerSet`, `parseType`, `parseOptionalType`, type-list helpers, and dimension parsing.
- Resource parsing validates that a `Dialect` implements `OpAsmDialectInterface` before resolving an `AsmDialectResourceHandle`.
- Cyclic parsing helpers push/pop opaque pointers into `ParserState::cyclicParsingStack`.

## Control Flow
The adapter methods are mostly thin wrappers. Required-token methods call `parser.parseToken` with interface-specific diagnostics; optional-token methods call `parser.consumeIf`. Higher-level methods delegate to parser-owned grammar functions and convert pointer/null results to `ParseResult` or `OptionalParseResult` as required by public parser interfaces. `emitError` marks `emittedError`, which lets custom parsers distinguish a callback failure from a diagnostic-producing failure.

## Dependencies
This file depends directly on `Parser.h`, public parser state declarations, `mlir/IR/Builders.h`, `mlir/IR/OpImplementation.h`, and LLVM Base64 support. It relies on interface contracts from `AsmParser`, `OpAsmParser`, and `DialectAsmParser` without owning syntax state itself.

## Integration Points
`DialectSymbolParser.cpp` subclasses this as `CustomDialectAsmParser` for dialect attribute/type parsing. `Parser.cpp` subclasses it as `CustomOpAsmParser` for registered and dialect-provided custom operation parsers. The adapter is also where custom parsers reach generic MLIR parsing for attributes, types, affine constructs, resources, symbol names, locations, and code completion.

## Risks
Because this file is a forwarding layer, incorrect success/failure conversion can silently change dialect parser behavior. `parseBase64Bytes` slices quotes/whitespace before decoding, so assumptions about valid Base64 token spelling matter. `parseFloat` notes possible precision loss because it parses via double precision before conversion. The cyclic parsing stack must be popped correctly by clients to avoid false recursive-cycle detection.

## Test/build signals
The file is header-only and compiled through users in `MLIRAsmParser`. Build coverage comes from `CMakeLists.txt` compiling parser translation units that include it. Behavioral signals are parser tests that exercise custom operation parsing, dialect attribute/type parsing, resource handles, Base64 byte parsing, code completion, and generic fallback parsing.
