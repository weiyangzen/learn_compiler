# Research: sources/rust-clippy/tests/ui/option_filter_map.rs

## Purpose

`sources/rust-clippy/tests/ui/option_filter_map.rs` is a Rust Clippy UI test for Option filter/map chains that can use combinators more directly. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `option_filter_map` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: Option filter/map chains that can use combinators more directly; focus area: Option predicates, map/or_else chains, and side effects.
- Lint configuration references: `clippy::option_filter_map, clippy::map_flatten, clippy::some_filter, clippy::unnecessary_map_on_constructor`.
- Local declarations: fn items: main, odds_out.

## Control Flow

`main` drives the primary diagnostic matrix; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real option filter map cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 40-line UI fixture under Clippy emits the expected `option_filter_map`-related diagnostics at 8 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior.
