# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/doggo-or-null.rs

## Purpose
Covers a union joining two simple structs and the resulting derive/default choices for union storage.

## Important APIs/Data Structures
- Structs: `Doggo`, `Null`.
- Unions: `DoggoOrNull`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`, `Hash`, `PartialEq`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `doggo-or-null.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Union fields cannot enforce active-variant invariants, so trait derivation and defaults must remain conservative.

## Test/Build Signals
- Source snapshot has 48 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
