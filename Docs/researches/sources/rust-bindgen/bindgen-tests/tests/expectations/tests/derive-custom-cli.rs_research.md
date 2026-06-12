# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-custom-cli.rs

## Purpose
Captures custom derive configuration supplied through CLI options, applying matching derives to selected structs, enums, and unions.

## Important APIs/Data Structures
- Structs: `foo_struct`, `non_matching`.
- Unions: `foo_union`.
- Enums: `foo_enum`.
- Derive coverage includes `Clone`, `Default`, `Hash`, `PartialEq`, `Eq`, `Copy`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-custom-cli.rs`.

## Risks
- Union fields cannot enforce active-variant invariants, so trait derivation and defaults must remain conservative.
- Floating-point fields block `Hash`, `Eq`, and `Ord` derives; accidentally deriving them would make the expectation uncompilable.

## Test/Build Signals
- Source snapshot has 44 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
