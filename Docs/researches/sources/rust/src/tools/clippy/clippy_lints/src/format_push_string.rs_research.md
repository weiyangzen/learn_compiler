# Research: sources/rust/src/tools/clippy/clippy_lints/src/format_push_string.rs

## Purpose
Implements `FORMAT_PUSH_STRING`, a pedantic lint detecting `format!(...)` results appended to an existing `String`, suggesting `write!` to avoid an intermediate allocation.

## Important APIs/Data Structures
`FormatPushString` stores `FormatArgsStorage`. `FormatSearchResults` distinguishes direct format calls from nested format calls inside `if`/`match` arms.

## Control Flow
`check_expr` recognizes `String::push_str` and `+=` on strings. It finds direct or nested `format!` calls in the appended argument. Direct cases get a concrete `let _ = write!(recv, args)` suggestion; nested cases get help and labels on format spans. Diagnostics note that `std/core::fmt::Write` may need importing.

## Dependencies
Uses macro utilities, format input span extraction, type checks for `String`, `std_or_core`, HIR method/assign/match/if forms, and source snippets.

## Integration Points
Runs as a late expression lint and shares parsed format arguments with other format lints.

## Risks
`write!` returns `Result`, so suggestions intentionally bind to `let _ =`. Nested control-flow cases cannot get a simple replacement.

## Test/Build Signals
Tests should cover `push_str(&format!(...))`, `+= &format!(...)`, nested `if` and `match`, non-string receivers, missing std/core, direct suggestion spans, and import notes.
