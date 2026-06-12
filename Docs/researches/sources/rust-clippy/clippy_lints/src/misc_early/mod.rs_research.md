# Research: sources/rust-clippy/clippy_lints/src/misc_early/mod.rs

## Purpose
Defines and dispatches a group of early AST lints: built-in type shadowing, mixed-case hex literals, redundant `@ _` and `[all @ ..]` patterns, separated/unseparated literal suffixes, unneeded field and wildcard patterns, and zero-prefixed decimal literals.

## Important APIs/Data Structures
The module declares nine lint statics and `declare_lint_pass!(MiscEarlyLints => [...])`. It owns submodules for the individual checks. `MiscEarlyLints::check_lit` parses `token::Lit` into `LitKind`, extracts suffixes, and routes integer or float literals to helpers.

## Control Flow
`check_generics` delegates generic parameters to `builtin_type_shadow`. `check_pat` skips external macros and runs the pattern helpers. `check_expr` skips external macros, then routes literal expressions to `check_lit`. Literal checking first obtains a source snippet that begins with an ASCII digit, then handles integer suffix style, mixed-case hex, zero prefixes, or float suffix style depending on parsed literal kind.

## Dependencies
The module depends on rustc AST literal and pattern APIs, `EarlyContext`, `snippet_opt`, and the helper submodules. It intentionally works before HIR lowering/type checking.

## Integration Points
This is the registration and orchestration point for all files in `misc_early/`. Each helper imports its lint static from this module, while this module decides when each helper is called.

## Risks
Snippet-based literal analysis is vulnerable to macro-expanded or compiler-generated literals; the digit-start guard is a mitigation. The combined pass means a caller-level macro skip affects all pattern helpers. Changes to rustc literal token parsing could require revisiting suffix extraction.

## Test/Build Signals
Tests should exercise each declared lint through this one pass, including macro expansions, binary/octal exemptions, zero value handling, integer/float suffixes, and pattern combinations. Build signals include rustc AST enum and `LitKind::from_token_lit` API changes.
