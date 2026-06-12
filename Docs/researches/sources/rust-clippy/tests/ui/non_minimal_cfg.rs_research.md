# Research: sources/rust-clippy/tests/ui/non_minimal_cfg.rs

## Purpose

`sources/rust-clippy/tests/ui/non_minimal_cfg.rs` is a Rust Clippy UI test for configuration predicates that can be simplified. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_minimal_cfg` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: configuration predicates that can be simplified; focus area: cfg attribute syntax, cfg! calls, all/any/not nesting, and feature predicates.
- Lint configuration references: `clippy::non_minimal_cfg`.
- Local declarations: fn items: hermit, wasi, the_end, any, main.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non minimal cfg cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 20-line UI fixture under Clippy emits the expected `non_minimal_cfg`-related diagnostics at 4 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior.
