# Research: sources/rust/tests/ui/macros/metavar-expressions/syntax-errors.rs

## Purpose
This UI test covers `syntax-errors` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: General syntax errors that apply to all matavariable expressions; // We don't invoke the macros here to ensure code gets rejected at the definition rather than.

## Important APIs/Data Structures
- Local macros: `dollar_dollar_in_the_lhs`, `empty_expression`, `extra_garbage_after_metavar`, `invalid_metavar`, `metavar_depth_is_not_literal`, `metavar_in_the_lhs`, `metavar_token_without_ident`, `metavar_with_literal_suffix`, `mve_without_parens`, `mve_wrong_delim`, `mvs_missing_paren`, `open_brackets_with_group`, ...`.
- Function contexts: `main`.
- Attributes/directives include `feature(macro_metavar_expr)`, `rustfmt::skip`, `rustfmt::skip`, `rustfmt::skip`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
