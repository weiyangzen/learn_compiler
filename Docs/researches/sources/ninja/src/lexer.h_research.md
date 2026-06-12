# Research: sources/ninja/src/lexer.h

## Purpose
Defines the manifest lexer interface shared by parser code and lexer tests.

## Important APIs/Data Structures
- `Lexer::Token` enumerates syntactic tokens used by `ManifestParser`.
- Public scanners read tokens, identifiers, paths, and variable values.
- `manifest_version_major/minor` store the parsed required version for escape compatibility checks.

## Control Flow
The header declares the sequencing contract: call `Start`, repeatedly call token or string-reading methods, optionally use `UnreadToken`/`PeekToken`, and call `Error` for contextual diagnostics. `ReadPath` and `ReadVarValue` are wrappers over the private `ReadEvalString` with path-sensitive delimiter rules.

## Dependencies
Includes `string_piece.h` and forward-declares `EvalString`. The implementation depends on generated scanner code in `lexer.cc`.

## Integration Points
`parser.h` owns a `Lexer`; `manifest_parser.cc` drives it for all manifest statements. Tests use the helper constructor that starts scanning `"input"`.

## Risks
`StringPiece` inputs are externally owned, so parsed buffers must outlive lexer use. `UnreadToken` rewinds only the last token, not arbitrary scanner state.

## Test/Build Signals
Covered by `lexer_test.cc` and by parser tests that assert exact token-related error text.
