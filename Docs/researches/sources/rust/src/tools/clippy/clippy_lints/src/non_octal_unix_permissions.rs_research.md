# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_octal_unix_permissions.rs

## Purpose
Warns when Unix permission APIs receive a decimal integer literal instead of an octal or binary literal.

## Important APIs/data structures
`NON_OCTAL_UNIX_PERMISSIONS` is a late lint. It recognizes method calls to `OpenOptionsExt::mode`, `DirBuilderExt::mode`, `PermissionsExt::set_mode`, and calls to `PermissionsExt::from_mode`.

## Control flow
`check_expr` matches method or function calls with one literal permission argument, verifies the receiver or callee diagnostic item, confirms the argument shares the expression context, and checks source text does not start with `0o` or `0b`. `show_error` suggests prefixing the literal with `0o`.

## Dependencies
Uses rustc HIR calls, typeck receiver ADT definitions, diagnostic symbols, source-text checks, snippet applicability, and Clippy diagnostics.

## Integration points
Runs as a late expression lint and depends on platform-specific extension trait diagnostic items being resolved by rustc.

## Risks
The suggested `0o{literal}` assumes the user intended the written digits as octal permission digits, which is usually but not always true. Non-literal computed modes are outside the lint.

## Test/build signals
Tests should cover all recognized APIs, decimal versus `0o` and `0b`, macro contexts, non-literal arguments, negative or invalid-looking literals if accepted, and suggestion text.
