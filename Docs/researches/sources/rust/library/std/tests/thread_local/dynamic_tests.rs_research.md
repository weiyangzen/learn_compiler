# Research: sources/rust/library/std/tests/thread_local/dynamic_tests.rs

## Purpose
This file tests dynamically initialized `thread_local!` values where initialization requires runtime code rather than a `const` initializer. It focuses on scalar computation, `HashMap`, and mutable `Vec` state through `RefCell`.

## Important APIs/Data Structures
- `thread_local!` defines runtime-initialized statics.
- `RefCell<HashMap<i32, i32>>` and `RefCell<Vec<u32>>` verify interior-mutability use with TLS.
- `LocalKey::with` is exercised through `FOO.with(...)` accessors.

## Control Flow
Each test declares a TLS key, accesses it on the current thread, and asserts that initialization occurred correctly. The `refcell_vec` test also mutates the vector after initialization and verifies the mutation is visible within the same thread-local instance.

## Dependencies
The file depends on `std::cell::RefCell`, `std::collections::HashMap`, and `std::thread_local`. It is included by `thread_local/lib.rs`.

## Integration Points
It complements the const-initialized TLS tests by covering lazy runtime initialization paths in the `thread_local!` macro expansion and TLS runtime.

## Risks
Failures would suggest lazy initialization, borrowing, or destructor registration problems. The file has no cross-thread checks, so it does not validate per-thread isolation beyond single-thread initialization semantics.

## Test/Build Signals
The three `#[test]` cases pass when dynamic TLS initialization and same-thread mutation work for nontrivial heap-backed values.
