# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-573-layout-test-failures.rs

## Purpose
records a reduced layout-test failure around nested vector-like structs.

## Important APIs/Data Structures
structs `Outer` and `AutoIdVector`.

## Control Flow
pure layout snapshot with no significant runtime behavior.

## Dependencies
standalone Rust declarations.

## Integration Points
integrates expectation testing for generated layout assertions in reduced C++ containers.

## Risks
risk is size/alignment or offset drift in nested struct lowering.

## Test/Build Signals
compile-time layout assertions are the test/build signal.
