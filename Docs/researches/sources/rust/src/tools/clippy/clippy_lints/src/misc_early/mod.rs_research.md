# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/mod.rs

## Purpose
Aggregates early AST lints for miscellaneous syntax patterns: built-in type shadowing, mixed-case hex literals, redundant patterns, literal suffix style, wildcard/rest pattern simplifications, and zero-prefixed decimal literals.

## Important APIs/Data Structures
Declares nine lints and the `MiscEarlyLints` pass. It imports helper modules and exposes `check_lit`, which parses token literals through `LitKind::from_token_lit` and routes integer/float cases to helper checks.

## Control Flow
`check_generics` visits generic params and calls `builtin_type_shadow::check`. `check_pat` skips external macros and runs the pattern helpers. `check_expr` skips external macros, then only processes literal expressions. `check_lit` fetches the source snippet, rejects snippets not starting with a digit, determines suffixes, dispatches literal suffix checks, mixed hex checks, and zero-prefix checks.

## Dependencies
Uses rustc AST, tokens, early lint context, source snippets, lint declarations, and the child modules in `misc_early`.

## Integration Points
Registered as `MiscEarlyLints` via `declare_lint_pass!`; child helpers depend on this file for lint declarations and dispatcher callbacks.

## Risks
As an early AST pass, it lacks type information and relies on source text. Macro expansion and eagerly-expanded built-ins require snippet filtering. Pattern helpers must avoid external macro spans.

## Test/Build Signals
Tests should cover each declared lint through the public pass, including macro-generated literals/patterns, integer and float suffixes, hex casing, zero-prefixed decimal literals, and all supported pattern rewrites.
