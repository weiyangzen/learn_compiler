# Research: sources/rust-clippy/clippy_lints/src/unnecessary_owned_empty_strings.rs

## Purpose
Defines `UNNECESSARY_OWNED_EMPTY_STRINGS`, replacing `&String::new()` or `&String::from("")` passed where `&str` is expected with `""`.

## Important APIs/Data Structures
`UnnecessaryOwnedEmptyStrings` implements expression checking directly.

## Control Flow
The pass matches immutable borrows of calls, resolves the called function, confirms the adjusted expression type is `&str`, then recognizes `String::new` or `String::from("")` and emits a machine-applicable replacement.

## Dependencies
Uses HIR borrow/call/path/literal forms, diagnostic names `string_new` and `from_fn`, lang item `String`, typeck results, and `span_lint_and_sugg`.

## Integration Points
Registered as a late expression lint.

## Risks
It only handles empty owned strings directly borrowed at the call site. Other empty-string constructors or aliases are intentionally ignored.

## Test/Build Signals
Test `&String::new()`, `&String::from("")`, non-empty strings, expected `&String` vs `&str`, aliases, macros, and nested call arguments.
