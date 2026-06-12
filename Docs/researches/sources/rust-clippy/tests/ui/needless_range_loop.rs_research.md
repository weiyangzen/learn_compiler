# Research: sources/rust-clippy/tests/ui/needless_range_loop.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_range_loop.rs` is a Rust Clippy UI test for range loops used mainly to index collections. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_range_loop` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: range loops used mainly to index collections; focus area: for-loop bounds, indexing expressions, enumerate suggestions, and mutation cases.
- Lint configuration references: `clippy::needless_range_loop, clippy::uninlined_format_args, clippy::unnecessary_literal_unwrap, clippy::useless_vec, clippy::manual_slice_fill`.
- Local declarations: fn items: main, f, g, index, partition, manual_copy_same_destination, new_for_index, test, needless_loop, issue_15068; struct items: Test; trait items: Handle; static/const items: STATIC, CONST, MAX_LEN.
- Compiletest directives: `no-rustfix`.
- Embedded intent/regression comments include: `ICE #746`, `Same source and destination - don't trigger lint`.
- Special coverage signals: non-rustfix or unfixable diagnostics.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless range loop cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::hint::black_box.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 245-line UI fixture under Clippy emits the expected `needless_range_loop`-related diagnostics at 16 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from non-rustfix or unfixable diagnostics.
