# Research: sources/rust-clippy/tests/ui/items_after_test_module/multiple_modules.rs

## Purpose
This UI test exercises Clippy behavior around module item ordering around statements or test modules in multiple modules scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Functions: f, g

## Control Flow
- The file is organized around f, g, each acting as a compile-time fixture rather than a runtime unit test.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Compiletest directives: check-pass

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- Module declarations such as tests, more_tests define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 13 lines, 128 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: check-pass.
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
