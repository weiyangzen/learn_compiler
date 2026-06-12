# Research: sources/rust-clippy/tests/ui/option_map_or_none.rs

## Purpose

`sources/rust-clippy/tests/ui/option_map_or_none.rs` is a Rust Clippy UI test for Option map-or-None patterns equivalent to and_then/map. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `option_map_or_none` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: Option map-or-None patterns equivalent to and_then/map; focus area: Option combinator selection.
- Lint configuration references: `clippy::bind_instead_of_map, clippy::option_map_or_none, clippy::result_map_or_into_option`.
- Local declarations: fn items: main.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real option map or none cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 32-line UI fixture under Clippy emits the expected `option_map_or_none`-related diagnostics at 5 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior.
