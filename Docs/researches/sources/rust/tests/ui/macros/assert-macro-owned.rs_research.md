# Research: sources/rust/tests/ui/macros/assert-macro-owned.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `assert macro owned`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; lint attributes `allow(non_fmt_panics)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
test directives `needs-subprocess`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: edition:2015..2021; run-fail; error-pattern:panicked; error-pattern:test-assert-owned; needs-subprocess. no inline diagnostic annotations in this source. edition-sensitive: edition:2015..2021.

## Source-Derived Notes
- Lint/topic tokens seen in source: `non_fmt_panics`.
- Macro calls present: `assert`.
