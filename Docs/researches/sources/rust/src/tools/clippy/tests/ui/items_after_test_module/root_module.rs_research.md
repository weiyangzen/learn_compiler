# Research: sources/rust/src/tools/clippy/tests/ui/items_after_test_module/root_module.rs

## Purpose
This Clippy UI test fixture exercises items declared after test modules in different module layouts (root_module scenario). It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::items_after_test_module`, `clippy::allow_attributes`.
- Rust lint/feature attributes also shape compilation: `dead_code`, `unused`.
- Imports/modules used by the fixture: `mod tests { //~^ items_after_test_module #[test] fn hi() {} } fn should_lint() {} const SHOULD_ALSO_LINT: usize = 1;`.
- Callable entry points and helpers include `main`, `should_not_lint`, `hi`, `should_lint`.
- Notable macro calls include `macro_rules`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod tests { //~^ items_after_test_module #[test] fn hi() {} } fn should_lint() {} const SHOULD_ALSO_LINT: usize = 1`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (1 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 22 lines, 17 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::items_after_test_module`, `clippy::allow_attributes`.
- Inline annotations provide 1 local diagnostic expectations for stderr comparison.
