# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-default-and-blocklist.rs

## Purpose
Ensures a blocklisted field type prevents automatic `Default` derivation and causes bindgen to emit an explicit `Default` implementation instead.

## Important APIs/Data Structures
- Structs: `BlocklistMe`, `ShouldNotDeriveDefault`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-default-and-blocklist.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Blocklisted types must not leak trait requirements that cannot be satisfied by the hidden or denied type.

## Test/Build Signals
- Source snapshot has 29 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
