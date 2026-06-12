# Research: sources/rust/tests/ui/lint/unknown-lints/unknown-lints-in-cfg-attr-97094.rs

## Purpose
Checks `unknown_lints` behavior across command-line levels, inline attributes, unstable lint names, and diagnostic suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unknown lints in cfg attr 97094`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`, `_bar`, `_foo`; macros `bar`; modules `baz`, `bar_allowed`, `bar_not_allowed`; lint attributes `deny(warnings)`, `allow(nonex_lint_fn)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `if`/`else` branches.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=7.

## Source-Derived Notes
- Notable comments: Ensure that unknown lints inside cfg-attr's are linted for | No warning for non-applying cfg | Allowing unknown lints works if inside cfg_attr.
- Lint/topic tokens seen in source: `unknown_lints`, `warnings`, `nonex_lint_top_level`, `bare_trait_object`, `nonex_lint_mod`, `nonex_lint_mod_inner`, `nonex_lint_fn`, `nonex_lint_in_macro`, `ing`.
- Macro calls present: `macro_rules`, `bar`.
