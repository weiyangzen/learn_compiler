# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/default_visibility_private_respects_cxx_access_spec.rs

## Purpose
Regression fixture for default-private C++ class handling where explicit C++ access specifiers must still expose bindgen bitfield accessors for public fields.

## Important APIs/Data Structures
- Structs: `__BindgenBitfieldUnit<Storage>`, `Point`, `Color`.
- Public functions/methods include `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, `r`, `set_r`, `r_raw`, `set_r_raw`, `g`, `set_g`, and 6 more.
- Derive coverage includes `Copy`, `Clone`, `Debug`, `Default`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`.

## Control Flow
- Bitfield access flows through generated `get`/`set` helpers, with raw pointer variants forwarding to the same storage logic after null checks or direct pointer access.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.
- bindgen bitfield helper storage.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `default_visibility_private_respects_cxx_access_spec.rs`.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Bit offsets, endian-dependent bit order, and raw bitfield accessors are fragile because a one-bit shift changes the C ABI view.
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 668 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
