# Research: sources/rust/tests/ui/extern/lgamma-linkage.rs

## Purpose
This UI test targets external linkage, ABI syntax, or FFI boundary behavior in `lgamma-linkage`, keeping coverage on compiler handling of external symbols, foreign items, or ABI-sensitive constructs.

## Important APIs and Data Structures
functions: to_c_int, lgamma, main; attributes: cfg(all(unix, not(target_os = "vxworks"))), cfg(windows), cfg(target_os = "vxworks")

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them

## Dependencies
imports std::ffi::{c_double, c_int}, std::mem; standard library APIs; foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/extern/lgamma-linkage.rs`

## Risks
target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
run-pass execution is expected after successful compilation; target/test filters: //@ ignore-wasm32 wasi-libc does not have lgamma, //@ ignore-sgx no libc

Notable harness directives: //@ run-pass; //@ ignore-wasm32 wasi-libc does not have lgamma; //@ ignore-sgx no libc
