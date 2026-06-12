# Research: sources/llvm-project/mlir/lib/AsmParser/ParserState.h

## Purpose
`ParserState.h` declares parser-wide mutable state shared by all internal parser components while reading an MLIR assembly source.

## Important APIs/data structures
- `SymbolState` stores attribute aliases, type aliases, dialect resource handles, and distinct attribute ids.
- `ParserState` stores the immutable `ParserConfig`, owned `Lexer`, current and last `Token`, `SymbolState &`, optional `AsmParserState *`, optional `AsmParserCodeCompleteContext *`, cyclic parsing stack, and default dialect stack.
- `defaultDialectStack` starts with `"builtin"` so top-level builtin module syntax can be elided.
- `cyclicParsingStack` is a `SetVector<const void *>` used by custom parsers to detect cyclic mutable attributes/types.

## Control Flow
Construction initializes the lexer from the source manager and immediately lexes the first token into `curToken`; `lastToken` begins as an error token. Parser components mutate `curToken`/`lastToken`, alias/resource maps, code-completion state, default dialect stack, and parser-state side channels through this shared object.

## Dependencies
The header depends on `Lexer.h`, MLIR attributes, operation implementation interfaces, and LLVM `SetVector`/`StringMap`. It forward-declares `OpAsmDialectInterface` through included MLIR headers.

## Integration Points
Every parser subclass receives a `ParserState &`. `DialectSymbolParser.cpp` reads/writes alias definitions and dialect resources. `Parser.cpp` pushes default dialect entries around custom operation parsing and passes `AsmParserState` lifecycle events. `AsmParserImpl.h` exposes cyclic parsing stack manipulation to custom parsers.

## Risks
`ParserState` is non-copyable because it contains live lexer/token cursor state. Shared mutable state means parser helper methods must carefully restore lexer positions and dialect-stack entries on all paths. Alias maps are source-file global; incorrect insertion or missing duplicate checks can affect later parses.

## Test/build signals
Build coverage comes from all parser sources including this header. Behavioral signals include initial token lexing, alias visibility across a file, default dialect elision in nested custom op regions, dialect resource reuse, cyclic parsing detection, and code-completion paths.
