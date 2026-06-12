# Research: sources/ninja/src/lexer_test.cc

## Purpose
Unit-tests the lexer behavior most likely to affect manifest compatibility and user diagnostics.

## Important APIs/Data Structures
- `Lexer` helper constructor, `ReadVarValue`, `ReadIdent`, and `ReadToken`.
- `EvalString::Serialize` exposes literal/special fragment boundaries.

## Control Flow
Tests construct small input strings, invoke lexer readers in sequence, and compare serialized results or exact error strings. The escaped-newline test first expects `$^` rejection, then sets manifest version fields and expects a literal newline.

## Dependencies
Depends on `lexer.h`, `eval_env.h`, and `test.h`.

## Integration Points
Protects assumptions used by `manifest_parser.cc`: variable-name grammar, path/value escape handling, whitespace handling, and diagnostic text.

## Risks
Exact string assertions make intentional diagnostic changes noisy. The tests are focused and do not cover every token in complex manifest context; parser tests cover that layer.

## Test/Build Signals
Passing lexer tests signal that escaped strings, identifiers, EOF comments, tabs, and version-gated newline escapes still behave as expected.
