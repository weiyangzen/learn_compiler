# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/do-not-derive-copy.rs

## Purpose
Confirms `Copy` derivation can be disabled while retaining `Debug` and `Default` on an otherwise copyable generated struct.

## Important APIs/Data Structures
- Structs: `WouldBeCopyButWeAreNotDerivingCopy`.
- Derive coverage includes `Debug`, `Default`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `do-not-derive-copy.rs`.

## Risks
- The main risk is expectation drift: small bindgen formatting, derive, or naming changes can break snapshot comparison even when behavior is unchanged.

## Test/Build Signals
- Source snapshot has 18 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
