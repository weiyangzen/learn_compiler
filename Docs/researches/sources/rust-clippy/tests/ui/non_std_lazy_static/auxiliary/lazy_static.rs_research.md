# Research: sources/rust-clippy/tests/ui/non_std_lazy_static/auxiliary/lazy_static.rs

## Purpose

`sources/rust-clippy/tests/ui/non_std_lazy_static/auxiliary/lazy_static.rs` is an auxiliary crate used by the non-standard lazy-static UI tests. It supplies local stand-ins/macros for third-party lazy initialization APIs so the primary tests can exercise `non_std_lazy_static` behavior without depending on external crates.

## Important APIs and Data Structures

- Target behavior: third-party lazy statics superseded by standard lazy initialization types; focus area: once_cell/lazy_static patterns, statics, MSRV, and macro origins.
- Lint configuration is supplied indirectly by the consuming UI test or compiletest setup.
- Local declarations: macro items: lazy_static, external.
- Special coverage signals: macro expansion coverage.

## Control Flow

macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non std lazy static cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

macro-originated spans can make suggestions unsafe or misleading

## Test and Build Signals

Success signal: compiling this 21-line UI fixture under Clippy emits the expected `non_std_lazy_static`-related diagnostics at 0 inline marker(s). Additional build signals come from macro expansion coverage.
