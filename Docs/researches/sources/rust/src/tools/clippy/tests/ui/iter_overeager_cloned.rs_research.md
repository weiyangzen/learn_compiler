# Research: sources/rust/src/tools/clippy/tests/ui/iter_overeager_cloned.rs

## Purpose
This Clippy UI test fixture exercises cloned calls placed before filtering or finding operations. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: This would fail if changed.; Should probably stay as it is.; `&Range<_>` doesn't implement `IntoIterator`.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_overeager_cloned`, `clippy::redundant_iter_cloned`, `clippy::filter_next`, `clippy::let_unit_value`, `clippy::useless_vec`, `clippy::double_ended_iterator_last`.
- Rust lint/feature attributes also shape compilation: `dead_code`.
- Imports/modules used by the fixture: `mod issue_16428 { #[derive(Clone)] struct Foo;`.
- Local data types include `S`, `Foo`.
- Implementation blocks cover `Iterator<Item = &'a (&'a u32, String)> + 'a, target: String, ) -> impl Iterator<Item = (&'a u32, String)> + 'a`, `Iterator<Item = &'a S<'a>> + 'a, target: String) -> impl Iterator<Item = S<'a>> + 'a`, `Foo`, `std::future::Future<Output = ()>>`.
- Callable entry points and helpers include `main`, `test_move`, `bar`, `cloned_flatten`, `do_async`, `async_move_map`, `async_move_for_each`, `move_closure`, `async_move_not_capturing_param`, `move_closure_not_capturing_param`.
- Notable macro calls include `vec`, `assert`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod issue_16428 { #[derive(Clone)] struct Foo`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (21 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 166 lines, 131 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_overeager_cloned`, `clippy::redundant_iter_cloned`, `clippy::filter_next`, `clippy::let_unit_value`, `clippy::useless_vec`, `clippy::double_ended_iterator_last`.
- Inline annotations provide 21 local diagnostic expectations for stderr comparison.
