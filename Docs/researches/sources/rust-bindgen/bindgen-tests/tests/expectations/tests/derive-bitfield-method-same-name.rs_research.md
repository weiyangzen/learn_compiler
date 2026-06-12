# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-bitfield-method-same-name.rs

## Purpose
Exercises name collision handling between C++ methods named like a bitfield field and generated bitfield getter/setter helpers.

## Important APIs/Data Structures
- Structs: `__BindgenBitfieldUnit<Storage>`, `Foo`.
- Public functions/methods include `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, `Foo_type`, `Foo_set_type_`, `Foo_set_type`, `type__bindgen_bitfield`, `set_type__bindgen_bitfield`, `type__bindgen_bitfield_raw`, and 5 more.
- Derive coverage includes `Copy`, `Clone`, `Debug`, `Default`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`.

## Control Flow
- Bitfield access flows through generated `get`/`set` helpers, with raw pointer variants forwarding to the same storage logic after null checks or direct pointer access.
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.
- `extern "C"` ABI declarations.
- bindgen bitfield helper storage.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-bitfield-method-same-name.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Bit offsets, endian-dependent bit order, and raw bitfield accessors are fragile because a one-bit shift changes the C ABI view.
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 617 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
