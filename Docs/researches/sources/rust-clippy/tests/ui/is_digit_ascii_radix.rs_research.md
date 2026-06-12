# Research: sources/rust-clippy/tests/ui/is_digit_ascii_radix.rs

## Purpose
This UI test exercises `clippy::is_digit_ascii_radix` coverage for is digit ascii radix scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::is_digit_ascii_radix
- Functions: main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::is_digit_ascii_radix)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::is_digit_ascii_radix, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 19 lines, 402 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::is_digit_ascii_radix)].
- Inline comments mark expected behavior, including: Should trigger the lint.; Should not trigger the lint..
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
