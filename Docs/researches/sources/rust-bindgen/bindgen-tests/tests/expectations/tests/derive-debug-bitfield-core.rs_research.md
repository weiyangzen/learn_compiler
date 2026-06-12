# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-debug-bitfield-core.rs

## Purpose
Verifies generated `Debug` support for bitfield-backed structs, including helper accessors and packed storage using `core` paths.

## Important APIs/Data Structures
- Structs: `__BindgenBitfieldUnit<Storage>`, `C`.
- Public functions/methods include `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, `a`, `set_a`, `a_raw`, `set_a_raw`, `b`, `set_b`, and 3 more.
- Derive coverage includes `Copy`, `Clone`, `Debug`, `Default`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`.

## Control Flow
- Bitfield access flows through generated `get`/`set` helpers, with raw pointer variants forwarding to the same storage logic after null checks or direct pointer access.
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `core` paths for no-std-compatible generation.
- bindgen bitfield helper storage.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-debug-bitfield-core.rs`.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Bit offsets, endian-dependent bit order, and raw bitfield accessors are fragile because a one-bit shift changes the C ABI view.
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 631 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Explicit `extern crate core` confirms this fixture checks `core` path emission.
