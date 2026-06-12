# Research: sources/rust/library/coretests/tests/lib.rs

## Purpose
This file is the crate root for Rust core library tests. It enables many unstable features, defines shared macros, declares all test modules, and provides a deterministic per-call-site test RNG helper.

## Important APIs/Data Structures
Key items are crate-level `#![feature(...)]` declarations, `#![deny(fuzzy_provenance_casts)]`, `#![deny(unsafe_op_in_unsafe_fn)]`, `assert_eq_const_safe!`, `test_runtime_and_compiletime!`, all `mod` declarations, and `test_rng`.

## Control Flow
Compile-time control flow is dominant: feature gates configure which unstable APIs tests may use, macros expand runtime/const paired tests, and module declarations register the suite. `test_rng` hashes the caller location, combines it with fixed bytes, and seeds `rand_xorshift::XorShiftRng`.

## Dependencies
The file depends on `core`, `std`, `rand`, `rand_xorshift`, and every declared sibling module.

## Integration Points
It is the integration point for the full coretests crate. Every listed source file in this work item is included directly or through modules declared here.

## Risks
Risks include missing feature gates, accidental module removal, macro changes that alter const/runtime coverage, and RNG seeding changes that reduce reproducibility.

## Test/Build Signals
Successful build means the feature set is coherent and the module tree resolves. Failures here often indicate suite-wide configuration problems rather than a single API regression.
