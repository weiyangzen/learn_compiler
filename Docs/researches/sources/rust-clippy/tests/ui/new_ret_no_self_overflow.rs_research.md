# Research: sources/rust-clippy/tests/ui/new_ret_no_self_overflow.rs

## Purpose

`sources/rust-clippy/tests/ui/new_ret_no_self_overflow.rs` is a Rust Clippy UI test for `new` constructors that do not return `Self`-like types. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `new_ret_no_self` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `new` constructors that do not return `Self`-like types; focus area: constructor naming conventions and opaque/associated return types.
- Lint configuration references: `clippy::new_ret_no_self, clippy::overflow`.
- Local declarations: fn items: new, main; struct items: Bomb, Bomb2.
- Special coverage signals: nightly feature gates.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real new ret no self cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 29-line UI fixture under Clippy emits the expected `new_ret_no_self`-related diagnostics at 1 inline marker(s). Additional build signals come from nightly feature gates.
