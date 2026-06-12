# Research: sources/rust/tests/ui/macros/macro-path-prelude-shadowing.rs

## Purpose
This UI test covers `macro-path-prelude-shadowing` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: as candidates for non-attribute macro invocations to avoid regressions.

## Important APIs/Data Structures
- Local macros: `add_macro_expanded_things_to_macro_prelude`.
- Custom macro invocations: `add_macro_expanded_things_to_macro_prelude`, `inline`.
- Built-in or standard macros exercised: `std::panic`.
- Function contexts: `check`, `main`.
- Attributes/directives include `feature(decl_macro)`, `macro_use`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `add_macro_expanded_things_to_macro_prelude`, `inline`, `std::panic` drive expansion and diagnostic generation.
- The function item(s) `check`, `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- `use` imports: `m2::*`.
- External crates declared in source: `macro_in_other_crate`.
- Declared modules/crates in source: `m1`, `m2`, `std`, `m3`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
