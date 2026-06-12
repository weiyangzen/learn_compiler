# Research: sources/rust-clippy/tests/ui/large_const_arrays.rs

## Purpose
This UI test exercises `clippy::large_const_arrays` coverage for large const arrays scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::large_const_arrays
- Functions: main
- Structs: S
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::large_const_arrays)]; #![allow(dead_code)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::large_const_arrays, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 47 lines, 1640 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::large_const_arrays)]; #![allow(dead_code)].
- Inline comments mark expected behavior, including: Should lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
