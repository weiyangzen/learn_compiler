# Research: sources/ninja/src/lexer.in.cc

## Purpose
Source template for the generated lexer implementation. It contains the hand-written methods and re2c scanner specifications used to produce `lexer.cc`.

## Important APIs/Data Structures
- Same `Lexer` public methods as `lexer.cc`: tokenization, identifier reads, eval string reads, and error formatting.
- re2c definitions for variable names, keywords, comments, whitespace, and `$` escape productions.
- Constants `kMinNewlineEscapeVersionMajor` and `kMinNewlineEscapeVersionMinor` gate `$^`.

## Control Flow
The file combines normal C++ with re2c blocks. `ReadToken`, `EatWhitespace`, `ReadIdent`, and `ReadEvalString` advance raw pointers through the input buffer, with `ReadEvalString` adding literal or variable fragments to `EvalString` and returning contextual errors for bad escapes or unexpected EOF.

## Dependencies
Depends on `lexer.h`, `eval_env.h`, and `util.h`, plus the re2c generation step in the build.

## Integration Points
This is the maintainable source for `lexer.cc`; changes here affect all manifest parsing. Tests should normally validate generated behavior rather than this file directly.

## Risks
Forgetting to regenerate `lexer.cc` after edits causes source/generated drift. The scanner relies on NUL termination and precise delimiter rules that are easy to regress.

## Test/Build Signals
Build rules that regenerate or compare `lexer.cc`, plus `lexer_test.cc` and `manifest_parser_test.cc`, are the key signals.
