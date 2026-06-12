# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-hash-struct-with-anon-struct-float.rs

## Purpose
Documents hash-derive suppression around floating-point fields or template instantiations, since floats do not implement `Hash`/`Eq`/`Ord`.

## Important APIs/Data Structures
- Structs: `foo`, `foo__bindgen_ty_1`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`, `PartialOrd`, `PartialEq`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::mem` layout assertions.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-hash-struct-with-anon-struct-float.rs`.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Floating-point fields block `Hash`, `Eq`, and `Ord` derives; accidentally deriving them would make the expectation uncompilable.

## Test/Build Signals
- Source snapshot has 32 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
