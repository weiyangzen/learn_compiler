# Research: sources/rust-clippy/clippy_lints/src/manual_string_new.rs

## Purpose
Implements `MANUAL_STRING_NEW`, replacing manual empty `String` construction from `""` with `String::new()`.

## Important APIs/Data Structures
The pass has no custom struct beyond `ManualStringNew`. Helpers parse empty string literals, method calls, and associated/free conversion calls.

## Control Flow
`check_expr` skips expansions and first confirms the expression type is the standard `String`. It then handles calls such as `String::from("")`, `String::try_from("")`, `From::from("")`, `TryFrom::try_from("")`, and methods such as `"".to_string()`, `"".to_owned()`, or `"".into()`. Nested call parsing catches `try_from("").unwrap()`-style receivers.

## Dependencies
Uses HIR expression/path/type matching, Rust lang item `String`, literal kind inspection, and diagnostic suggestion helpers.

## Integration Points
Standalone late lint over expressions. It integrates with type checking to ensure only actual `String` expressions are linted.

## Risks
The function-name matching is syntactic and may miss aliases or wrapper constructors. It avoids expanded code and non-String results.

## Test/Build Signals
Tests should cover each constructor form, nested unwrap/expect receivers, non-empty strings, non-String targets, macro expansions, and type inference contexts.
