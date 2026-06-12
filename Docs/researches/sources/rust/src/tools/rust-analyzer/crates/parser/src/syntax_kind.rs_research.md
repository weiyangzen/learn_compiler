# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/syntax_kind.rs

## Purpose
Wraps the generated `SyntaxKind` enum with conversion and identifier/trivia helper methods.

## Important APIs/Data Structures
`SyntaxKind`, `From<u16>`, `From<SyntaxKind> for u16`, `is_trivia`, and `is_any_identifier`.

## Control Flow
Conversions assume generated discriminants fit in `u16`; `is_any_identifier` treats current/latest-edition keywords as identifier-like for parser logic that accepts names.

## Dependencies
Depends on generated syntax kind data and `Edition`.

## Integration Points
Imported throughout lexer, parser, grammar, token sets, and tests as the central token/node kind namespace.

## Risks
Unsafe transmute relies on `repr(u16)` and the `__LAST` sentinel. Keyword/edition changes require regenerated code and helper behavior to stay aligned.

## Test/Build Signals
Failures surface across nearly every parser test; token-set tests also guard assumptions about token discriminant ranges.
