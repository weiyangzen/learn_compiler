# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-partialeq-anonfield.rs

## Purpose
Covers anonymous-field naming and the decision not to derive `PartialEq` when nested anonymous storage blocks it.

## Important APIs/Data Structures
- Structs: `rte_mbuf`, `rte_mbuf__bindgen_ty_1`.
- Derive coverage includes `Copy`, `Clone`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-partialeq-anonfield.rs`.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Union fields cannot enforce active-variant invariants, so trait derivation and defaults must remain conservative.

## Test/Build Signals
- Source snapshot has 45 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
