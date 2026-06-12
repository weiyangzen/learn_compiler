# Research: sources/rust/src/tools/clippy/tests/ui/case_sensitive_file_extension_comparisons.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::case_sensitive_file_extension_comparisons`. It contains 71 line(s) and 7 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `ends_with`, `is_rust_file`, `main`, `msrv_check`
- structs: `TestStruct`, `should`
- impl targets: `TestStruct`
- lint attribute surface: `warn(clippy::case_sensitive_file_extension_comparisons)`, `allow(dead_code)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::string::String`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::case_sensitive_file_extension_comparisons`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::case_sensitive_file_extension_comparisons)]`
- 7 inline diagnostic expectation anchor(s)

