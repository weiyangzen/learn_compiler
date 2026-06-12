# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-default-consts.rs

## Purpose
Verifies default enum style as constants plus type aliases rather than Rust enum items or bitfield newtypes.

## Important APIs/Data Structures
- Structs: `foo`.
- Type aliases: `foo__bindgen_ty_1`, `Foo`, `Type`, `NoDebug`, `Debug`.
- Constants: `foo_FOO_A`, `foo_FOO_B`, `Foo_Bar`, `Foo_Qux`, `MinusOne`, `One`, `NoDebug_NoDebug1`, `NoDebug_NoDebug2`, `Debug_Debug1`, `Debug_Debug2`.
- Modules: `Neg`.
- Derive coverage includes `Debug`, `Copy`, `Clone`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `enum-default-consts.rs`.
- Generated modules preserve or intentionally flatten C++ namespace structure for downstream Rust path resolution.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 42 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
