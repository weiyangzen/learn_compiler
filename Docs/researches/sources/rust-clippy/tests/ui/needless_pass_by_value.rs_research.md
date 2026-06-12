# Research: sources/rust-clippy/tests/ui/needless_pass_by_value.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_pass_by_value.rs` is a Rust Clippy UI test for parameters passed by value though borrowing would suffice. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_pass_by_value` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parameters passed by value though borrowing would suffice; focus area: ownership, Copy/drop behavior, public API boundaries, and macro/proc-macro contexts.
- Lint configuration references: `clippy::needless_pass_by_value, clippy::option_option, clippy::redundant_clone, clippy::redundant_pattern_matching, clippy::single_match, clippy::uninlined_format_args, clippy::needless_lifetimes, clippy::this`.
- Local declarations: fn items: foo, consume, bar, test_borrow_trait, test_fn, test_match, test_destructure, test_blanket_ref, issue_2114, baz and 16 more; struct items: Wrapper, S, CopyWrapper, Obj, Option; trait items: Foo, Serialize, FalsePositive, Bar, Club.
- Compiletest directives: `no-rustfix`.
- Embedded intent/regression comments include: ``v` should be warned`, `V implements `Borrow<V>`, but should be warned correctly`, `x should be warned, but y is ok`, `x and y should be warned, but z is ok`, `shouldn't warn on extern funcs`, `The following 3 lines should not cause an ICE. See #2831`, and 2 more.
- Special coverage signals: non-rustfix or unfixable diagnostics, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; match expressions cover pattern-sensitive lint behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless pass by value cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::borrow::Borrow, use std::collections::HashSet, use std::convert::AsRef, use std::mem::MaybeUninit.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 233-line UI fixture under Clippy emits the expected `needless_pass_by_value`-related diagnostics at 27 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from non-rustfix or unfixable diagnostics, unsafe-code coverage.
