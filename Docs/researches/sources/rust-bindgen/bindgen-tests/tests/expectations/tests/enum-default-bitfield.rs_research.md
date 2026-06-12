# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-default-bitfield.rs

## Purpose
Verifies default enum style as bitfield newtypes, including bitwise operator implementations and explicit debug/no-debug variants.

## Important APIs/Data Structures
- Structs: `foo`, `foo__bindgen_ty_1`, `Foo`, `NoDebug`, `Debug`.
- Type aliases: `Type`.
- Constants: `foo_FOO_A`, `foo_FOO_B`, `Bar`, `Qux`, `MinusOne`, `One`, `NoDebug1`, `NoDebug2`, `Debug1`, `Debug2`.
- Modules: `Neg`.
- Derive coverage includes `Debug`, `Copy`, `Clone`, `Hash`, `PartialEq`, `Eq`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.
- Enum bitfield newtypes implement bitwise operators by combining their inner integer values and returning a new wrapper value.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `enum-default-bitfield.rs`.
- Generated modules preserve or intentionally flatten C++ namespace structure for downstream Rust path resolution.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 160 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
