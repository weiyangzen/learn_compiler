# Research: sources/rust-clippy/tests/ui/int_plus_one.rs

## Purpose
This UI test exercises `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::int_plus_one` coverage for int plus one scenarios. The source relies on its code shape and path placement rather than explicit crate-level lint attributes.

## Important APIs/Data Structures
- Lint targets: clippy::no_effect, clippy::unnecessary_operation, clippy::int_plus_one
- Functions: main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- No explicit imports or crate attributes; depends only on Rust prelude/core language constructs in this file.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::no_effect, clippy::unnecessary_operation, clippy::int_plus_one, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 33 lines, 1192 bytes.
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
