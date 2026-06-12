# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-partialeq-core.rs

## Purpose
Verifies `PartialEq` generation while targeting `core` instead of `std` paths.

## Important APIs/Data Structures
- Structs: `C`.
- Derive coverage includes `Debug`, `Copy`, `Clone`, `PartialEq`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `core` paths for no-std-compatible generation.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-partialeq-core.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 24 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Explicit `extern crate core` confirms this fixture checks `core` path emission.
