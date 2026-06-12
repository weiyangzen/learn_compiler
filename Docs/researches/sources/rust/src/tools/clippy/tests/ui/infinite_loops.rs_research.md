# Research: sources/rust/src/tools/clippy/tests/ui/infinite_loops.rs

## Purpose
This Clippy UI test fixture exercises loop forms that never break or return. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: 'inner has statement to break 'outer loop, but it was broken out of early by a labeled child loop; This `return` does not return the function, so it doesn't count; Should not lint (issue #13511).

## Important APIs/Data Structures
- Clippy lint gates: `clippy::never_loop`, `clippy::while_let_loop`, `clippy::infinite_loop`, `clippy::let_underscore_future`, `clippy::empty_loop`.
- Imports/modules used by the fixture: `extern crate proc_macros;`, `use proc_macros::{external, with_span};`, `mod issue_12338 { use super::do_something;`, `mod issue_14000 { use super::do_something;`, `mod tokio_spawn_test { use super::do_something;`, `mod issue15541 { async fn good() -> ! { loop { std::future::pending().await } } async fn bad() { //~v infinite_loop loop { std::future::pending().await } } } mod issue16155 { #![allow(clippy::empty_loop)] use super::do_something;`.
- Local data types include `Foo`, `MyTrait`.
- Implementation blocks cover `MyTrait for String`.
- Callable entry points and helpers include `do_something`, `no_break`, `all_inf`, `no_break_return_some_ty`, `no_break_never_ret`, `no_break_never_ret_noise`, `inner_fn`, `has_direct_break_1`, `has_direct_break_2`, `has_indirect_break_1`.
- Notable macro calls include `println`, `with_span`, `matches`, `set_or_ret`, `macro_rules`, `panic`, `todo`, `assert_eq`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `extern crate proc_macros`, `proc_macros::{external, with_span}`, `mod issue_12338 { super::do_something`, `mod issue_14000 { super::do_something`, `mod tokio_spawn_test { super::do_something`, `mod issue15541 { async fn good() -> ! { loop { std::future::pending().await } } async fn bad() { //~v infinite_loop loop { std::future::pending().await } } } mod issue16155 { #![allow(clippy::empty_loop)] super::do_something`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (32 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 592 lines, 520 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::never_loop`, `clippy::while_let_loop`, `clippy::infinite_loop`, `clippy::let_underscore_future`, `clippy::empty_loop`.
- Inline annotations provide 32 local diagnostic expectations for stderr comparison.
