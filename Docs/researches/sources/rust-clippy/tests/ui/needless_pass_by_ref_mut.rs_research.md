# Research: sources/rust-clippy/tests/ui/needless_pass_by_ref_mut.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_pass_by_ref_mut.rs` is a Rust Clippy UI test for parameters typed `&mut` but used immutably. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_pass_by_ref_mut` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parameters typed `&mut` but used immutably; focus area: function signatures, receiver use, alias analysis, async lowering, and trait method exceptions.
- Lint configuration references: `clippy::if_same_then_else, clippy::no_effect, clippy::ptr_arg, clippy::redundant_closure_call, clippy::uninlined_format_args, clippy::needless_pass_by_ref_mut`.
- Local declarations: fn items: foo, foo2, foo3, foo4, foo5, foo6, non_mut_ref, bar, mushroom, method and 60 more; struct items: Bar, Mut, A, Data, MutSelf; trait items: Babar, method, MutSelfTrait.
- Compiletest directives: `no-rustfix`.
- Embedded intent/regression comments include: `Should not warn.`, `Should not warn because we return it.`, `Should not warn because `s` is used as mutable.`, `Should not warn here since it's a trait method.`, `Should not warn (checking variable aliasing).`, `Should not warn because `NonNull::from` also accepts `&mut`.`, and 2 more.
- Special coverage signals: non-rustfix or unfixable diagnostics, lint expectation attributes, async function coverage, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; async functions check lowered futures without depending on runtime execution. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless pass by ref mut cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::ptr::NonNull; proc-macro support types or auxiliary macro expansion.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading unsafe blocks and raw operations should not be rewritten past semantic boundaries async lowering can hide moves and borrows from simple syntactic checks

## Test and Build Signals

Success signal: compiling this 404-line UI fixture under Clippy emits the expected `needless_pass_by_ref_mut`-related diagnostics at 34 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Expectation attributes (1) also verify that lint-level expectation handling remains compatible with this case. Additional build signals come from non-rustfix or unfixable diagnostics, lint expectation attributes, async function coverage, unsafe-code coverage.
