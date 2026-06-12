# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/error-E0600-cannot-apply-unary-negation-to-u32.rs

## Purpose
This Rust expectation validates bindgen output for bindgen expectation output. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `error-E0600-cannot-apply-unary-negation-to-u32` test case. 

## Important APIs and Data Structures
- Constants: `a`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 3 lines of expected output.
