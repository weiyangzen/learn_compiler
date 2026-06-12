# Research: sources/rust/src/tools/rustfmt/tests/source/configs/indent_style/block_call.rs

## Purpose
Configuration-specific rustfmt source fixture for `indent_style=Block` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `impl Foo`, `fn map_pixel_to_coords`, `fn issue1420`, `fn query`, `fn future_rayon_wait_1_thread`, `impl Cursor`, `fn foo`, `fn issue1581`, `fn issue1651`. Rustfmt option markers: `indent_style: Block`. Fixture metrics: 133 lines, 12 comment/doc lines, 6 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under indent_style=Block; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
use imports: `std::sync::mpsc::channel`; macro calls: `try`, `assert_eq`, `debug_assert_eq`, `try_opt`; depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/indent_style/block_call.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `indent_style: Block`.
