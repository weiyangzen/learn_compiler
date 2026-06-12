# Research: sources/ninja/src/lexer.cc

## Purpose
Generated lexer implementation for Ninja manifest syntax. It tokenizes top-level statements and reads escaped variable values and paths into `EvalString` objects.

## Important APIs/Data Structures
- `Lexer::Start`, `ReadToken`, `UnreadToken`, `PeekToken`, `ReadIdent`, `ReadPath`, and `ReadVarValue`.
- Token enum values from `lexer.h` including `BUILD`, `RULE`, `POOL`, separators, `INDENT`, `NEWLINE`, and `TEOF`.
- Internal pointers `ofs_` and `last_token_` track scanner position and error location.

## Control Flow
`ReadToken` uses re2c-generated state machines to skip comments, classify keywords, punctuation, identifiers, newlines, indentation, EOF, and illegal bytes. `EatWhitespace` consumes spaces and escaped newlines after tokens. `ReadEvalString` accumulates literal and special variable spans, treats paths as space/colon/pipe-delimited, handles `$` escapes, and gates `$^` newline literals on `ninja_required_version >= 1.14`.

## Dependencies
Depends on `lexer.h`, `eval_env.h` for `EvalString`, `string_piece.h`, and `util.h` for fatal/error helpers.

## Integration Points
`Parser` and `ManifestParser` call this lexer for every `.ninja` file. Lexer error formatting feeds user-facing manifest diagnostics and test expectations.

## Risks
Generated code must stay synchronized with `lexer.in.cc`. Pointer arithmetic assumes NUL-terminated input from the parser. Small changes in whitespace or escape rules can alter manifest compatibility.

## Test/Build Signals
`lexer_test.cc` covers identifiers, variable expansion syntax, tabs, comments at EOF, bad escapes, and `$^` version gating. Manifest parser tests provide broader integration coverage.
