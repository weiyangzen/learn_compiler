# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/duplicated_constants_in_ns.rs

## Purpose
Checks duplicate constant names in sibling namespaces remain scoped and do not collide in generated Rust.

## Important APIs/Data Structures
- Constants: `FOO`.
- Modules: `root`, `foo`, `bar`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `duplicated_constants_in_ns.rs`.
- Generated modules preserve or intentionally flatten C++ namespace structure for downstream Rust path resolution.

## Risks
- Namespace flattening or merging can cause Rust name collisions if paths are not scoped exactly as expected.

## Test/Build Signals
- Source snapshot has 16 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
