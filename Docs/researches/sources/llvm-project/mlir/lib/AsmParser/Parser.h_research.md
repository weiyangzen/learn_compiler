# Research: sources/llvm-project/mlir/lib/AsmParser/Parser.h

## Purpose
`Parser.h` declares the internal `mlir::detail::Parser` base class. It centralizes parser-global helpers for token consumption, diagnostics, resource parsing, type parsing, attribute parsing, location parsing, affine parsing, dialect symbol parsing, and code completion.

## Important APIs/data structures
- `Parser` stores a `Builder builder` and a protected `ParserState &state`.
- State accessors expose `ParserState`, `MLIRContext`, `llvm::SourceMgr`, current/last token, token spelling, and encoded source locations.
- Token APIs include `consumeIf`, `consumeToken`, `resetToken`, `parseToken`, optional string/integer/keyword helpers, and float literal conversion.
- Type APIs declare parsing of function, complex, memref, tensor, tuple, vector, dimension lists, and general optional/non-function types.
- Attribute APIs declare generic/optional parsing, dictionaries, dense/sparse/resource/dense-array elements, strided layouts, distinct attributes, and extended attributes.
- Location APIs declare all location-instance parsers.
- Affine APIs declare references and SSA-id affine parsing hooks.
- Code-completion APIs enqueue expected-token, dialect, operation, attribute, type, and dialect-symbol completions.

## Control Flow
Specialized parser subclasses and translation units share one `ParserState`. The base class advances tokens through the lexer, uses helper routines for common grammar patterns, and delegates larger grammar categories to implementation files. Resetting tokens is supported for dialect symbols and other grammar paths that scan raw text and then resume normal lexing.

## Dependencies
The header depends on `ParserState.h`, MLIR builders, operation parser interfaces, LLVM optional support, and MLIR/LLVM parser result abstractions. Many methods are declared here and implemented across `Parser.cpp`, `AttributeParser.cpp`, `DialectSymbolParser.cpp`, `LocationParser.cpp`, `AffineParser.cpp`, and `TypeParser.cpp`.

## Integration Points
`AsmParserImpl.h` wraps this class for public parser interfaces. `OperationParser` and `TopLevelOperationParser` subclass it in `Parser.cpp`. Attribute, type, dialect-symbol, location, and affine parser implementation files extend the same class so they can share lexer state and diagnostics.

## Risks
The class is intended to avoid non-trivial local state; adding state here instead of `ParserState` can break re-instantiation/subparser assumptions. `resetToken` intentionally does not update `lastToken`, which matters for operation end locations. Optional parsing methods must preserve token state correctly when returning `std::nullopt`.

## Test/build signals
Build coverage comes from all parser implementation files. Behavioral coverage should include every parser category that crosses file boundaries: attributes using types, locations using attributes, dialect symbols using token reset, affine parsing from custom op parsers, and code completion.
