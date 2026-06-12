# Research: sources/rust-clippy/tests/ui/needless_lifetimes.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_lifetimes.rs` is a Rust Clippy UI test for explicit lifetimes that can be elided. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_lifetimes` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: explicit lifetimes that can be elided; focus area: function, impl, trait, method, and type signatures.
- Lint configuration references: `clippy::needless_lifetimes, clippy::elidable_lifetime_names, clippy::boxed_local, clippy::extra_unused_type_parameters, clippy::needless_pass_by_value, clippy::redundant_allocation, clippy::unnecessary_wraps, clippy::get_first, clippy::msrv, clippy::extra_unused_lifetimes, clippy::redundant_closure_call`.
- Local declarations: fn items: distinct_lifetimes, distinct_and_static, same_lifetime_on_input, only_static_on_input, mut_and_static_input, in_and_out, multiple_in_and_out_1, multiple_in_and_out_2a, multiple_in_and_out_2b, func and 72 more; struct items: X, Foo, Test, ExternalStruct, Copied, Generic; trait items: WithLifetime, LintContext, BadTrait, bounds, Bar, method, ExternalTrait, ParallelIterator.
- Compiletest directives: `aux-build:proc_macros.rs`.
- Embedded intent/regression comments include: `Should not warn because it won't build without the lifetime.`, `Should warn because there is no lifetime on `Drop`, so this would be`, `Don't warn on these; see issue #292.`, `See issue #740.`, `issue #issue2944`, `don't lint because they refer to outer lifetimes`, and 2 more.
- Special coverage signals: auxiliary crate builds, lint expectation attributes, macro expansion coverage, async function coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 11 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; async functions check lowered futures without depending on runtime execution; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless lifetimes cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use proc_macros::inline_macros, use std::ops::Deref, use std::rc::Rc, use std::sync::Arc, use proc_macros::external, use std::sync::MutexGuard; compiletest auxiliary crates: proc_macros.rs; proc-macro support types or auxiliary macro expansion.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading async lowering can hide moves and borrows from simple syntactic checks embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 568-line UI fixture under Clippy emits the expected `needless_lifetimes`-related diagnostics at 42 inline marker(s). Allow attributes (3) suppress neighboring lints so this file remains focused on its target behavior. Expectation attributes (3) also verify that lint-level expectation handling remains compatible with this case. Additional build signals come from auxiliary crate builds, lint expectation attributes, macro expansion coverage, async function coverage.
