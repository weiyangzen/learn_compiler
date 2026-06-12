# Research: sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_fixable.rs

## Purpose

`sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_fixable.rs` is a Rust Clippy UI test for third-party lazy statics superseded by standard lazy initialization types. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_std_lazy_static` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: third-party lazy statics superseded by standard lazy initialization types; focus area: once_cell/lazy_static patterns, statics, MSRV, and macro origins.
- Lint configuration references: `clippy::non_std_lazy_statics, clippy::declare_interior_mutable_const, clippy::msrv, clippy::this`.
- Local declarations: fn items: main, non_static, calling_replaceable_fns; static/const items: LAZY_FOO, LAZY_BAR, LAZY_BAZ, LAZY_QUX, DONT_DO_THIS.
- Compiletest directives: `aux-build:once_cell.rs`, `aux-build:lazy_static.rs`.
- Special coverage signals: auxiliary crate builds, lint expectation attributes, macro expansion coverage, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 4 nested module(s) isolate regression or namespace-sensitive cases; if/else branches cover positive and negative simplification cases; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non std lazy static cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use once_cell::sync::Lazy, use once_cell::sync::Lazy, use lazy_static::lazy_static, use once_cell::sync::Lazy, use once_cell::sync::Lazy; compiletest auxiliary crates: once_cell.rs, lazy_static.rs.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 80-line UI fixture under Clippy emits the expected `non_std_lazy_static`-related diagnostics at 7 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Expectation attributes (1) also verify that lint-level expectation handling remains compatible with this case. Additional build signals come from auxiliary crate builds, lint expectation attributes, macro expansion coverage, unsafe-code coverage.
