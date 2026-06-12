# Research: sources/rust-clippy/tests/ui/items_after_test_module/auxiliary/submodule.rs

## Purpose
This UI test exercises Clippy behavior around module item ordering around statements or test modules in submodule scenarios. The source relies on its code shape and path placement rather than explicit crate-level lint attributes.

## Important APIs/Data Structures
- Functions: in_submodule

## Control Flow
- The file is organized around in_submodule, each acting as a compile-time fixture rather than a runtime unit test.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- No explicit imports or crate attributes; depends only on Rust prelude/core language constructs in this file.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The file sits in an auxiliary module path and is consumed by neighboring item-order tests rather than acting as the primary lint crate alone.
- Module declarations such as tests define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 4 lines, 48 bytes.
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
