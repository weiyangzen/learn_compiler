# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_owned_empty_strings.rs

## Purpose
This lint detects references to owned empty `String` values passed where an adjusted `&str` is expected, suggesting the empty string literal.

## Important APIs/Data Structures
The pass is `UnnecessaryOwnedEmptyStrings`. It matches address-of expressions around `String::new()` or `String::from("")`.

## Control Flow
`check_expr` looks for immutable borrow expressions whose inner expression is a function call path. It verifies the adjusted expression type is `&str`, then either recognizes `string_new` or recognizes `String::from` with an empty string literal and inner expression type `String`. It emits a machine-applicable replacement with `""`.

## Dependencies
It depends on HIR expression matching, diagnostic item names `string_new` and `from_fn`, `String` lang item checks, adjusted type information, and Clippy suggestions.

## Integration Points
This standalone `LateLintPass` runs on expressions and complements broader string/style lints.

## Risks
It is deliberately narrow and misses equivalent empty owned strings built in other ways. It relies on adjusted type being `&str` to avoid changing calls that actually require `&String`.

## Test/Build Signals
Tests should cover `&String::new()`, `&String::from("")`, non-empty `String::from`, expected `&String` contexts, aliases/imports, and macro expansions. Build risk is low.
