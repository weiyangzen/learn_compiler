# Research: sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_unfixable.rs

## Purpose

`sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_unfixable.rs` is a Rust Clippy UI test for third-party lazy statics superseded by standard lazy initialization types. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_std_lazy_static` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: third-party lazy statics superseded by standard lazy initialization types; focus area: once_cell/lazy_static patterns, statics, MSRV, and macro origins.
- Lint configuration references: `clippy::non_std_lazy_statics, clippy::this`.
- Local declarations: fn items: calling_irreplaceable_fns, main; static/const items: LAZY_FOO, LAZY_BAR, LAZY_BAZ.
- Compiletest directives: `aux-build:once_cell.rs`, `aux-build:lazy_static.rs`, `no-rustfix`.
- Special coverage signals: non-rustfix or unfixable diagnostics, auxiliary crate builds, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 2 nested module(s) isolate regression or namespace-sensitive cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non std lazy static cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use once_cell::sync::Lazy, use lazy_static::lazy_static; compiletest auxiliary crates: once_cell.rs, lazy_static.rs.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors macro-originated spans can make suggestions unsafe or misleading unsafe blocks and raw operations should not be rewritten past semantic boundaries

## Test and Build Signals

Success signal: compiling this 44-line UI fixture under Clippy emits the expected `non_std_lazy_static`-related diagnostics at 6 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from non-rustfix or unfixable diagnostics, auxiliary crate builds, unsafe-code coverage.
