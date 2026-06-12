# Research: sources/rust/tests/ui/macros/metavar-expressions/concat-usage-errors.rs

## Purpose
This UI test covers `concat-usage-errors` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `bad_literal_non_string`, `bad_literal_string`, `bad_tt_literal`, `dollar_sign_without_referenced_ident`, `empty`, `ending_invalid_unicode`, `ending_number`, `ending_valid_unicode`, `starting_invalid_unicode`, `starting_number`, `starting_valid_unicode`, `syntax_errors`, ...`.
- Custom macro invocations: `bad_literal_non_string`, `bad_literal_string`, `bad_tt_literal`, `dollar_sign_without_referenced_ident`, `empty`, `ending_invalid_unicode`, `ending_number`, `ending_valid_unicode`, `starting_invalid_unicode`, `starting_number`, `starting_valid_unicode`, `syntax_errors`, ...`.
- Function contexts: `main`.
- Attributes/directives include `feature(macro_metavar_expr_concat)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `bad_literal_non_string`, `bad_literal_string`, `bad_tt_literal`, `dollar_sign_without_referenced_ident`, `empty`, `ending_invalid_unicode`, `ending_number`, `ending_valid_unicode`, ...` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
