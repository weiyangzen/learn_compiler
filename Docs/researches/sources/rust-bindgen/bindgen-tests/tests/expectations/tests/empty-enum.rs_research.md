# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/empty-enum.rs

## Purpose
Documents representations for empty and forward-declared enums/classes across constified, module, and rustified enum styles.

## Important APIs/Data Structures
- Enums: `EmptyRustified`, `EmptyClassRustified`, `ForwardClassRustified`.
- Type aliases: `EmptyConstified`, `Type`, `EmptyClassConstified`, `ForwardClassConstified`.
- Modules: `EmptyModule`, `EmptyClassModule`, `ForwardClassModule`.
- Derive coverage includes `Debug`, `Copy`, `Clone`, `Hash`, `PartialEq`, `Eq`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `empty-enum.rs`.
- Generated modules preserve or intentionally flatten C++ namespace structure for downstream Rust path resolution.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- The main risk is expectation drift: small bindgen formatting, derive, or naming changes can break snapshot comparison even when behavior is unchanged.

## Test/Build Signals
- Source snapshot has 34 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
