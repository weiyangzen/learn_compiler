# Research: sources/rust-clippy/tests/ui/useless_borrows_in_formatting.rs

## Purpose
Checks redundant borrows passed to formatting macros for display/debug formatting, including nested references, mutable references, field accesses, blocks, parenthesized expressions, and dynamic format parameters.

## Important APIs/Data Structures
Primary lint: `clippy::useless_borrows_in_formatting`. Uses `println!`, string and slice values, arrays, field wrappers, macro wrappers, and format argument width/precision parameters.

## Control Flow
`main` alternates linting cases and controls such as unsized slice formatting, pointer formatting, macro-origin arguments, and large array handling.

## Dependencies
Relies on Rust format-args lowering and Clippy UI annotations.

## Integration Points
Exercises format argument analysis, span provenance, and applicability decisions for removing `&` safely.

## Risks
Removing borrows can change pointer formatting, unsized coercions, or suggested output size for large arrays.

## Test/Build Signals
Comments list expected `useless_borrows_in_formatting` diagnostics; file comments document targeted `TESTNAME` commands.
