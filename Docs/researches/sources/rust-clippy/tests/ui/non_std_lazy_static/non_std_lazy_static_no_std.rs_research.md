# Research: sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_no_std.rs

## Purpose

`sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_no_std.rs` is a Rust Clippy UI test for third-party lazy statics superseded by standard lazy initialization types. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_std_lazy_static` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: third-party lazy statics superseded by standard lazy initialization types; focus area: once_cell/lazy_static patterns, statics, MSRV, and macro origins.
- Lint configuration references: `clippy::non_std_lazy_statics`.
- Local declarations: fn items: main; static/const items: LAZY_FOO, LAZY_BAR.
- Compiletest directives: ` check-pass`, `aux-build:once_cell.rs`, `aux-build:lazy_static.rs`.
- Special coverage signals: auxiliary crate builds, no_std compilation.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non std lazy static cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use lazy_static::lazy_static, use once_cell::sync::Lazy; compiletest auxiliary crates: once_cell.rs, lazy_static.rs; `core`-only/no_std environment.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

changes to `non_std_lazy_static` detection or suggestions can alter expected UI diagnostics

## Test and Build Signals

Success signal: compiling this 22-line UI fixture under Clippy emits the expected `non_std_lazy_static`-related diagnostics at 0 inline marker(s). Additional build signals come from auxiliary crate builds, no_std compilation.
