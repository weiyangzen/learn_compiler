# Research: sources/rust-clippy/tests/ui/or_fun_call.rs

## Purpose

`sources/rust-clippy/tests/ui/or_fun_call.rs` is a Rust Clippy UI test for eager fallback calls in `or`/`unwrap_or` style APIs. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `or_fun_call` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: eager fallback calls in `or`/`unwrap_or` style APIs; focus area: lazy fallback combinators and side-effect preservation.
- Lint configuration references: `clippy::or_fun_call, clippy::borrow_as_ptr, clippy::uninlined_format_args, clippy::unnecessary_wraps, clippy::unnecessary_literal_unwrap, clippy::unnecessary_result_map_or_else, clippy::unnecessary_option_map_or_else, clippy::useless_vec, clippy::msrv, clippy::unwrap_or_default`.
- Local declarations: fn items: or_fun_call, new, default, make, test_or_with_ctors, f, ptr_to_ref, foo, bar, more_than_max_suggestion_highest_lines_0 and 16 more; struct items: Foo, FakeDefault, Bar, Entry; enum items: Enum, X; static/const items: T, _.
- Embedded intent/regression comments include: `don't lint index vec`, `we also test for const promotion, this makes sure we don't hit that`, `Issue 4514 - early return`, `#12877 - make sure we don't ICE in type_certainty`, `Don't lint, suggested code is an infinite recursion`, `issue #12973`.
- Special coverage signals: unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 7 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real or fun call cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::collections::{BTreeMap, HashMap}, use std::time::Duration, use super::*, use std::ops::Add.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 498-line UI fixture under Clippy emits the expected `or_fun_call`-related diagnostics at 49 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from unsafe-code coverage.
