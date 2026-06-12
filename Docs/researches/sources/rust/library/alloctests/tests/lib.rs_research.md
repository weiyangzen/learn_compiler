# Research: sources/rust/library/alloctests/tests/lib.rs

## Purpose
Serves as the root of the standalone `alloctests` integration test crate. It enables nightly features, imports `alloc`, declares all test modules, and provides shared hash and RNG helpers.

## Important APIs/Data Structures
Important items are crate feature attributes, `extern crate alloc`, module declarations, helper `hash<T: Hash>`, helper `test_rng`, and `test_boxed_hasher`.

## Control Flow
Compilation enables feature gates and loads all declared modules. Shared helpers are then available through `crate::hash` and `crate::test_rng`. The root test checks that boxed concrete and boxed trait-object hashers produce the same hash as a direct hasher.

## Dependencies
Depends on `std::hash::{DefaultHasher, Hash, Hasher}`, `rand`, `rand_xorshift`, and every declared test module. This report only covers the listed source files, but the module list also names additional alloctests modules.

## Integration Points
This root wires the integration-test suite together. Listed child files such as `arc.rs`, `boxed.rs`, `collections/mod.rs`, `rc.rs`, `slice.rs`, and sort modules are reached through these declarations.

## Risks
Feature-gate drift or module rename drift breaks the entire test crate. Shared helpers must remain deterministic enough for tests but not accidentally force identical random seeds at every call site.

## Test/Build Signals
Build success validates feature and module wiring. `test_boxed_hasher` asserts boxed hasher behavior, while most runtime signals come from child modules.
