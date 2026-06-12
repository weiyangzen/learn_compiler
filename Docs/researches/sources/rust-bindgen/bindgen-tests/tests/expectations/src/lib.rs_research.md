# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/src/lib.rs

## Purpose
Empty `src/lib.rs` root for the expectation crate's conventional source layout.

## Important APIs/Data Structures
No APIs or data structures are declared.

## Control Flow
Cargo compiles this empty root while test files under `tests/` carry generated binding assertions.

## Dependencies
Depends only on Cargo's standard `src/lib.rs` discovery.

## Integration Points
Provides a normal crate structure for `tests_expectations` without adding non-generated behavior.

## Risks
Like the sibling root file, emptiness is intentional; adding code here can alter crate-level lint or dependency behavior for expectation tests.

## Test/Build Signals
Compiles as part of `cd bindgen-tests/tests/expectations && cargo test`.
