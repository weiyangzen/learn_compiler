# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/disable-namespacing.rs

## Purpose
Verifies output when namespace modules are disabled and a namespaced C++ type is flattened to a top-level Rust alias.

## Important APIs/Data Structures
- Type aliases: `Baz`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `disable-namespacing.rs`.

## Risks
- The main risk is expectation drift: small bindgen formatting, derive, or naming changes can break snapshot comparison even when behavior is unchanged.

## Test/Build Signals
- Source snapshot has 2 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
