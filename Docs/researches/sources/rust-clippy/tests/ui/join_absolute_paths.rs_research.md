# Research: sources/rust-clippy/tests/ui/join_absolute_paths.rs

## Purpose
This UI test exercises `clippy::needless_raw_string_hashes`, `clippy::join_absolute_paths` coverage for join absolute paths scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::needless_raw_string_hashes, clippy::join_absolute_paths
- Functions: main
- API families used: path/io APIs

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![allow(clippy::needless_raw_string_hashes)]; #![warn(clippy::join_absolute_paths)]
- Imports: std::path::{Path, PathBuf}

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::needless_raw_string_hashes, clippy::join_absolute_paths, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 36 lines, 806 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::needless_raw_string_hashes)]; #![warn(clippy::join_absolute_paths)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
