# Research: sources/rust-clippy/tests/ui/get_last_with_len.rs

## Purpose
This UI test exercises `clippy::get_last_with_len`, `clippy::useless_vec` coverage for get last with len scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::get_last_with_len, clippy::useless_vec
- Functions: dont_use_last, indexing_two_from_end, index_into_last, use_last_with_different_vec_length, in_field, main
- Structs: S
- API families used: collection APIs

## Control Flow
- Entry/driver functions include dont_use_last, main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::get_last_with_len)]; #![allow(unused, clippy::useless_vec)]
- Imports: std::collections::VecDeque

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::get_last_with_len, clippy::useless_vec, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 53 lines, 1069 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::get_last_with_len)]; #![allow(unused, clippy::useless_vec)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
