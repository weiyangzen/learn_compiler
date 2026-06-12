# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-debug-opaque.rs

## Purpose
Checks `Debug` derivation for opaque array storage and a containing user struct.

## Important APIs/Data Structures
- Structs: `__BindgenOpaqueArray<T>`, `Opaque`, `OpaqueUser`.
- Derive coverage includes `PartialEq`, `Eq`, `Copy`, `Clone`, `Debug`, `Hash`, `Default`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::mem` layout assertions.
- bindgen opaque array helper.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-debug-opaque.rs`.

## Risks
- Manual `Default` implementations must avoid invalid values for opaque, pointer, array, or C++ object fields.

## Test/Build Signals
- Source snapshot has 33 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
