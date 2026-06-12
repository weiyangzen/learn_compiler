# Research: sources/llvm-project/mlir/lib/Query/QueryParser.h

## Purpose
Declares `QueryParser`, the per-line state object used to parse and complete mlir-query commands.

## Important APIs/data structures
The class stores the mutable remaining `line`, immutable `QuerySession &qs`, optional `completionPos`, and accumulated `llvm::LineEditor::Completion`s. Static APIs are `parse` and `complete`. Private helpers include `lexWord`, `endQuery`, `completeMatcherExpression`, and `doParse`.

## Control Flow
The header defines the parser state shape: static entry points construct a parser, `doParse` consumes words from `line`, and completion paths collect candidates instead of returning a concrete query.

## Dependencies
Depends on `mlir/Query/Query.h`, `QuerySession`, LLVM line editor completions, and `StringRef`.

## Integration Points
Included by `Query.cpp` and implemented by `QueryParser.cpp`; not a public end-user command surface but a local implementation boundary.

## Risks
The parser stores completion position as a raw `const char *`, so lifetime and buffer identity must remain stable during parsing.

## Test/build signals
Build failures would appear in query library compilation. Behavioral coverage comes from parser/completion tests that exercise the static entry points.
