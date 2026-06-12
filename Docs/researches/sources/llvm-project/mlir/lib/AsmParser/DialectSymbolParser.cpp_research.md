# Research: sources/llvm-project/mlir/lib/AsmParser/DialectSymbolParser.cpp

## Purpose
`DialectSymbolParser.cpp` parses extended dialect attributes and types, alias references, pretty dialect symbol bodies, and public string-based `mlir::parseAttribute`/`mlir::parseType` entry points.

## Important APIs/data structures
- `CustomDialectAsmParser` subclasses `AsmParserImpl<DialectAsmParser>` and exposes `getFullSymbolSpec`.
- `Parser::parseDialectSymbolBody` scans balanced `<...>` bodies, including nested brackets/braces/parentheses, strings, `->`, and code-completion positions.
- `parseExtendedSymbol` is a template shared by attributes and types. It handles alias lookup, dialect namespace extraction, pretty/verbose forms, source locations, and trailing symbol data.
- `Parser::parseExtendedAttr` delegates registered dialect attributes to `Dialect::parseAttribute` or constructs `OpaqueAttr` for unknown dialects. It also verifies requested typed attribute constraints.
- `Parser::parseExtendedType` delegates to `Dialect::parseType` or constructs `OpaqueType`.
- `parseSymbol` creates a temporary `SourceMgr`, `SymbolState`, `ParserState`, and `Parser` for standalone parsing from a string.

## Control Flow
Extended parsing begins from `#...` or `!...`. The shared template consumes the prefixed identifier, determines whether it is an alias or dialect symbol, scans any immediately attached body, and calls a caller-supplied constructor. For registered dialects, the parser temporarily resets the lexer cursor to the captured symbol data and invokes the dialect parser through `CustomDialectAsmParser`; afterward it restores the original token stream. Public parse functions parse one symbol and either report trailing characters or return the byte count read.

## Dependencies
This file depends on `AsmParserImpl.h`, `Parser.h`, public `AsmParserState`, dialect interfaces, builtin attributes/types, `AsmState`, `MLIRContext`, and LLVM `MemoryBuffer`/`SourceMgr`.

## Integration Points
`AttributeParser.cpp` calls `parseExtendedAttr`; type parsing calls `parseExtendedType`. Dialects plug in through `Dialect::parseAttribute` and `Dialect::parseType`. `AsmParserState` is updated for alias uses. Public APIs `mlir::parseAttribute` and `mlir::parseType` expose this machinery to callers outside full operation parsing.

## Risks
`parseDialectSymbolBody` performs raw pointer scanning and lexer resets, so off-by-one errors can corrupt token position or captured symbol data. Pretty symbol parsing must distinguish aliases, dotted dialect names, and immediately adjacent `<...>` data. Unknown dialect fallback creates opaque symbols, which is intended but can mask missing dialect registration when callers expected custom parsing. Code completion intentionally aborts normal parsing by returning null symbols.

## Test/build signals
Build coverage comes through `MLIRAsmParser`. Behavioral tests should include dialect attributes/types in verbose and pretty form, aliases, undefined aliases, opaque fallback, registered dialect custom parsing, code completion within symbol bodies, and standalone `parseAttribute`/`parseType` byte-count behavior.
