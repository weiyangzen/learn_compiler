# Research: sources/llvm-project/mlir/examples/toy/Ch1/include/toy/Lexer.h

## Purpose
Implements the Toy language lexer used by chapter 1 parser code.

## Important APIs/Data Structures
`Location`, enum `Token`, abstract class `Lexer`, methods `getCurToken`, `getNextToken`, `consume`, `getId`, `getValue`, `getLastLocation`, and concrete `LexerBuffer`.

## Control Flow
The lexer keeps a current line buffer supplied by `readNextLine`, reads one character ahead, skips whitespace/comments, recognizes identifiers/keywords, numeric literals, EOF, and otherwise returns ASCII punctuation tokens. `LexerBuffer` serves lines from a memory range.

## Dependencies
Depends on LLVM `StringRef` and C++ `cstdlib`, `memory`, and `string`.

## Integration Points
Provides tokens and source locations for the Toy parser and AST construction in chapter 1.

## Risks
Number lexing accepts repeated dots and delegates validation to `strtod`. `LexerBuffer::readNextLine` pointer bounds require a valid buffer range. Token names preserve a typo-like `tok_parenthese_*` spelling used by consumers.

## Test/Build Signals
Build signal is `toyc-ch1` compilation; functional signal is correct tokenization of Toy source including keywords, comments, punctuation, numbers, and identifiers.
