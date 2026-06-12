# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1554.rs

## Purpose
This Rust expectation validates bindgen output for regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1554` test case. The expectation also records non-exhaustive enum behavior for Rust callers.

## Important APIs and Data Structures
- Enums: `Planet`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
as a golden file, any formatter or generator drift can look like a behavioral change.

## Test and Build Signals
Contains 10 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
