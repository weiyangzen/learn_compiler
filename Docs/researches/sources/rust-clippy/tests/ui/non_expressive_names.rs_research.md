# Research: sources/rust-clippy/tests/ui/non_expressive_names.rs

## Purpose

`sources/rust-clippy/tests/ui/non_expressive_names.rs` is a Rust Clippy UI test for identifier names that are too short or visually unclear. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_expressive_names` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: identifier names that are too short or visually unclear; focus area: local bindings, function parameters, fields, and recovery after syntax errors.
- Lint configuration references: `clippy::println_empty_string, clippy::let_unit_value, clippy::single_match, clippy::just_underscores_and_digits`.
- Local declarations: fn items: fill, underscores_and_numbers, issue2927, issue3078, bar, main; struct items: InstSplit, Bar; enum items: MaybeInst.

## Control Flow

`main` drives the primary diagnostic matrix; match expressions cover pattern-sensitive lint behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non expressive names cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 64-line UI fixture under Clippy emits the expected `non_expressive_names`-related diagnostics at 6 inline marker(s). Allow attributes (3) suppress neighboring lints so this file remains focused on its target behavior.
