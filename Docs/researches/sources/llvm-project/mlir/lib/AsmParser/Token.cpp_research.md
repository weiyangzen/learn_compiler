# Research: sources/llvm-project/mlir/lib/AsmParser/Token.cpp

## Purpose
`Token.cpp` implements utility methods for MLIR assembly tokens: source locations/ranges, numeric conversion, string and hex-string decoding, symbol-reference extraction, keyword identification, fixed spelling lookup, and code-completion classification.

## Important APIs/data structures
- Location helpers: `getLoc`, `getEndLoc`, and `getLocRange`.
- Integer helpers: `getUnsignedIntegerValue`, static `getUInt64IntegerValue`, `getHashIdentifierNumber`, `getIntTypeBitwidth`, and `getIntTypeSignedness`.
- Floating helper: `getFloatingPointValue`.
- String helpers: `getStringValue`, `getHexStringValue`, and `getSymbolReference`.
- `getTokenSpelling(Kind)` maps punctuation/keyword token kinds to fixed strings via `TokenKinds.def`.
- `isKeyword` and `isCodeCompletionFor` classify tokens for parser dispatch and completion-specific behavior.

## Control Flow
Most methods interpret the token's stored `StringRef spelling`. String decoding drops delimiter characters, handles simple escapes and two-hex-digit byte escapes, and returns an unescaped `std::string`. Hex string decoding requires a quoted string beginning with `0x`, an even nibble count, and valid hex data. Keyword and spelling functions use macro-generated switch cases from `TokenKinds.def`.

## Dependencies
This file depends on `Token.h`, MLIR support aliases, LLVM string extras, LLVM error handling, and standard optional/string/cstdint support.

## Integration Points
`Lexer.cpp` creates tokens whose spellings these methods decode. `Parser.cpp`, `AttributeParser.cpp`, `LocationParser.cpp`, and dialect parsing use token conversions for identifiers, literals, strings, result numbers, and diagnostics. `ParsedResourceEntry` uses hex-string decoding for resource blobs.

## Risks
The implementation assumes the lexer has already validated token shape; malformed tokens can trip assertions in string escape paths. Hex detection checks spelling prefixes directly, so token spelling conventions must remain stable. `getTokenSpelling` deliberately aborts for non-fixed token kinds, so callers must only pass punctuation or keyword kinds.

## Test/build signals
Compiled through `MLIRAsmParser`. Tests should exercise string escape decoding, quoted symbol references, hex strings, integer overflow handling, signed/unsigned integer type parsing, hash result numbers, keyword classification, fixed punctuation spelling, and code-completion token matching.
