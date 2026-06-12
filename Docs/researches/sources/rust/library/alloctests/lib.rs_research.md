# Research: sources/rust/library/alloctests/lib.rs

## Purpose
Defines the internal `alloctests` crate used to test `alloc` internals in a no-std configuration while still importing `std` for test harness support. It enables unstable features and directly includes selected `alloc` implementation modules for white-box tests.

## Important APIs/Data Structures
Important structure includes crate attributes, `extern crate alloc as realalloc`, `extern crate std`, the Rust 2024 prelude import, `extern crate test`, `mod testing`, `use realalloc::*`, path-included modules `collections`, `raw_vec`, and `wtf8`, and `test_helpers::test_rng`.

## Control Flow
Compilation first enables all required language and library features, aliases the real `alloc` crate, imports `std` macros and prelude, then exposes alloc APIs and includes internal modules by path. `test_helpers::test_rng` builds a per-call-site xorshift seed from a random-state hash.

## Dependencies
Depends on `realalloc`, `std`, `test`, `rand`, and `rand_xorshift`. It also depends on path-relative `alloc/src` modules, but this report only observes the inclusion points declared here.

## Integration Points
This is the root crate for internal allocation tests. It lets tests access non-public fields and helpers by compiling alloc implementation files inside the test crate, and it shares `testing` helpers with the module tree.

## Risks
The crate is tightly coupled to nightly features and internal module paths. Feature list drift can break builds. Directly including implementation modules increases sensitivity to private API and path changes.

## Test/Build Signals
Build success is the strongest signal: missing features, lint failures, or moved path modules fail early. Test execution depends on `#[cfg(test)]`, nightly `test`, and the Rust library build configuration.
