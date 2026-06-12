# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-debug-mangle-name.rs

## Purpose
Covers debug formatting for a struct whose C field name is mangled to avoid Rust keyword/name conflicts and includes an anonymous union.

## Important APIs/Data Structures
- Structs: `perf_event_attr`.
- Unions: `perf_event_attr__bindgen_ty_1`.
- Derive coverage includes `Copy`, `Clone`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-debug-mangle-name.rs`.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Union fields cannot enforce active-variant invariants, so trait derivation and defaults must remain conservative.
- Floating-point fields block `Hash`, `Eq`, and `Ord` derives; accidentally deriving them would make the expectation uncompilable.

## Test/Build Signals
- Source snapshot has 74 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
