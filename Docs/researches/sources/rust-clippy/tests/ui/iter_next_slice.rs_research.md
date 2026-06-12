# Research: sources/rust-clippy/tests/ui/iter_next_slice.rs

## Purpose
This UI test exercises `clippy::iter_next_slice`, `clippy::useless_vec` coverage for iter next slice scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::iter_next_slice, clippy::useless_vec
- Functions: main
- API families used: iterator adapters, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::iter_next_slice)]; #![allow(clippy::useless_vec)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_next_slice, clippy::useless_vec, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 28 lines, 649 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::iter_next_slice)]; #![allow(clippy::useless_vec)].
- Inline comments mark expected behavior, including: Should be replaced by s.first(); Should be replaced by s.get(2); Should be replaced by v.get(5); Should be replaced by v.first(); Shouldn't be linted since this is not a Slice or an Array.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
