# Research: sources/rust/tests/ui/lint/unused/unused-assign-148960.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused assign 148960`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `test_one_extra_assign`, `test_two_extra_assign`, `test_indirect_assign`, `drop`, `test_unused_variable`, `main`; structs `Point`, `Foo`; 1 impl block(s); lint attributes `deny(unused)`, `allow(dead_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-fail. inline diagnostics: ERROR=6.

## Source-Derived Notes
- Notable comments: testcase for issue #148418.
- Lint/topic tokens seen in source: `unused`, `dead_code`.
- Macro calls present: `println`.
