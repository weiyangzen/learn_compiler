# Research: sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_other_once_cell.rs

## Purpose

`sources/rust-clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_other_once_cell.rs` is a Rust Clippy UI test for third-party lazy statics superseded by standard lazy initialization types. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_std_lazy_static` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: third-party lazy statics superseded by standard lazy initialization types; focus area: once_cell/lazy_static patterns, statics, MSRV, and macro origins.
- Lint configuration references: `clippy::non_std_lazy_statics`.
- Local declarations: fn items: use_once_cell_race; static/const items: LAZY_BAZ.
- Compiletest directives: ` check-pass`, `aux-build:once_cell.rs`.
- Embedded intent/regression comments include: `Should not error, since we used a type besides `sync::Lazy``.
- Special coverage signals: auxiliary crate builds.

## Control Flow

top-level declarations compile under the `non_std_lazy_static` lint configuration. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non std lazy static cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use once_cell::sync::Lazy; compiletest auxiliary crates: once_cell.rs.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

negative examples protect against over-eager linting

## Test and Build Signals

Success signal: compiling this 14-line UI fixture under Clippy emits the expected `non_std_lazy_static`-related diagnostics at 0 inline marker(s). Additional build signals come from auxiliary crate builds.
