# Research: sources/rust/tests/ui/lint/unused_parens_remove_json_suggestion.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused parens remove json suggestion`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`, `f`; lint attributes `deny(unused_parens)`, `allow(unreachable_code)`, `allow(unused_braces)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `while` loops, `for` loops, `if`/`else` branches, `break` control flow, `return` paths.

## Dependencies
test directives `compile-flags: --error-format json`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Identifier spelling and Unicode codepoints are significant and should not be normalized by editors or formatters. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: compile-flags: --error-format json; run-rustfix. inline diagnostics: ERROR=9.

## Source-Derived Notes
- Notable comments: The output for humans should just highlight the whole span without showing | the suggested replacement, but we also want to test that suggested | replacement only removes one set of parentheses, rather than naïvely.
- Lint/topic tokens seen in source: `unused`, `unused_parens`, `unused_braces`, `unreachable_code`.
- Macro calls present: `println`.
