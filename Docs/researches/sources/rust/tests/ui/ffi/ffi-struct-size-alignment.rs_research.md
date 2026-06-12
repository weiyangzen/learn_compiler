# Research: sources/rust/tests/ui/ffi/ffi-struct-size-alignment.rs

## Purpose
This UI test targets FFI layout and foreign static handling in `ffi-struct-size-alignment`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: KEYGEN; functions: malloc, main; attributes: allow(dead_code), allow(improper_ctypes)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
imports std::ffi::{c_uint, c_void}; standard library APIs; foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/ffi/ffi-struct-size-alignment.rs`

## Risks
target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
