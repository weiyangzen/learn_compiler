# Research: sources/rust/tests/ui/lint/unused/unused_assignment.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `unused assignment`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; structs `S`; lint attributes `warn(unused)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
extern crates `unused_assignment_proc_macro`; imports `unused_assignment_proc_macro::Drop`; feature gates or feature-like attributes `proc_macro`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass; proc-macro: unused_assignment_proc_macro.rs. inline diagnostics: WARN=1.

## Source-Derived Notes
- Notable comments: Unused assignments to an unused variable should trigger only the `unused_variables` lint and not | also the `unused_assignments` lint. This test covers the situation where the span of the unused | variable identifier comes from a different scope to the binding pattern - here, from a proc.
- Lint/topic tokens seen in source: `unused`, `unused_variables`.
