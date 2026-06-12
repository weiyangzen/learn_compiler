# Research: sources/llvm-project/mlir/lib/AsmParser/Lexer.h

## Purpose
`Lexer.h` declares the `mlir::Lexer` class used by the assembly parser to tokenize one source buffer and provide encoded source locations for diagnostics or IR attachment.

## Important APIs/data structures
- Public constructor accepts an `llvm::SourceMgr`, `MLIRContext *`, and optional `AsmParserCodeCompleteContext *`.
- `lexToken()` returns the next `Token`.
- `getEncodedSourceLocation(SMLoc)` converts source-manager locations to MLIR `Location`.
- `resetPointer(const char *)` supports parser lookahead and reparsing from captured raw positions.
- `getBufferBegin`, `getBufferEnd`, and `getCodeCompleteLoc` expose raw buffer bounds and completion pointer.
- Private members store `sourceMgr`, `context`, `curBuffer`, `curPtr`, and `codeCompleteLoc`.

## Control Flow
The header defines only small inline helpers. `formToken` constructs tokens from a start pointer to the current cursor. Parser code drives the lexer by repeatedly calling `lexToken`, and may reset `curPtr` when grammar-specific scanning needs to hand control back to tokenization.

## Dependencies
`Lexer.h` depends on `Token.h` and public `mlir/AsmParser/AsmParser.h`. It forward-declares `mlir::Location` and uses LLVM source manager/string abstractions through included declarations.

## Integration Points
`ParserState` owns the lexer and stores the current and last token. `Parser.h` exposes location encoding, source manager access, and token reset functionality by forwarding to `Lexer`. `DialectSymbolParser.cpp` relies on buffer-bounds and pointer reset APIs while scanning dialect symbol bodies.

## Risks
The class is intentionally non-copyable because it owns cursor state into a buffer. Any caller using `resetPointer` must supply a pointer inside the active buffer and understand that `lastToken` is not automatically updated. Code-completion behavior is tied to raw source pointers rather than line/column objects.

## Test/build signals
This header is compiled via `Lexer.cpp` and parser users. Build failures would surface from mismatches with `ParserState` or `Parser` inline methods. Behavioral validation comes from lexer/parser tests covering token streams, location encoding, reset behavior, and code-completion token generation.
