# Research: sources/rust-clippy/tests/ui/integer_division_remainder_used.rs

## Purpose
This UI test exercises `clippy::integer_division_remainder_used`, `clippy::op_ref` coverage for integer division remainder used scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::integer_division_remainder_used, clippy::op_ref
- Functions: div, rem, main
- Structs: CustomOps
- Impl blocks: std::ops::Div for CustomOps, std::ops::Rem for CustomOps
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::integer_division_remainder_used)]; #![allow(unused_variables)]; #![allow(clippy::op_ref)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::integer_division_remainder_used, clippy::op_ref, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 50 lines, 1195 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::integer_division_remainder_used)]; #![allow(unused_variables)]; #![allow(clippy::op_ref)].
- Inline comments mark expected behavior, including: should trigger; should not trigger on custom Div and Rem.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
