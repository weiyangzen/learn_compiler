# Research: sources/llvm-project/mlir/include/mlir/AsmParser/AsmParser.h

## Purpose
This header declares the public MLIR assembly parser entry points for parsing full source files into blocks and parsing individual attributes, types, affine maps, and integer sets from strings.

## Important APIs/Data Structures
`parseAsmSourceFile` parses a `llvm::SourceMgr` into a destination `Block` using `ParserConfig`. Optional `AsmParserState` records detailed textual source mapping, and optional `AsmParserCodeCompleteContext` receives code-completion events.

`parseAttribute` parses one attribute string into an `MLIRContext`, optionally with an expected `Type`, consumed-character count, and null-terminated-string optimization flag. `parseType` is the type equivalent. `parseAffineMap` and `parseIntegerSet` parse complete affine map and integer set strings.

## Control Flow
For full source parsing, operations are appended to the target block, or inserted before the current terminator if the block is non-empty. Success returns `LogicalResult::success`; failure emits diagnostics through the context's registered error handler. When supplied, `AsmParserState` is populated with source locations of definitions and uses, and code-completion context receives parser events.

For single entity parsing, the parser consumes the string and either returns the parsed object or a null object on diagnostics. If `numRead` is not supplied, trailing tokens cause failure; if it is supplied, successful parsing reports the consumed character count.

## Dependencies
The header includes `mlir/IR/AsmState.h` and `<cstddef>`. It uses LLVM `SourceMgr` and `StringRef`, and MLIR `Block`, `ParserConfig`, `LogicalResult`, `Attribute`, `Type`, `AffineMap`, `IntegerSet`, `MLIRContext`, `AsmParserState`, and `AsmParserCodeCompleteContext`.

## Integration Points
This is the front-door API for textual MLIR ingestion by tools, tests, bindings, and transformations. Language tooling can combine `parseAsmSourceFile` with `AsmParserState` for source mapping and `AsmParserCodeCompleteContext` for completion.

## Risks
The destination block mutation semantics matter when parsing into non-empty blocks with terminators. Supplying `numRead` changes trailing-token behavior for attribute/type parsing. `AsmParserState` has extra cost and should only be requested by tooling that needs source mappings.

## Test/Build Signals
Tests should cover successful and failing file parses, parsing into empty and terminated blocks, diagnostic emission, parser state population, code-completion callback paths, partial attribute/type parsing with `numRead`, trailing-token rejection without `numRead`, and affine map/integer set full-string parsing.
