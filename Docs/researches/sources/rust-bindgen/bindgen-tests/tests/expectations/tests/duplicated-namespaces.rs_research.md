# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/duplicated-namespaces.rs

## Purpose
Minimal regression fixture showing repeated namespaces collapse to a single generated `root` module.

## Important APIs/Data Structures
- Modules: `root`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- only Rust core language items emitted by bindgen.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `duplicated-namespaces.rs`.
- Generated modules preserve or intentionally flatten C++ namespace structure for downstream Rust path resolution.

## Risks
- Namespace flattening or merging can cause Rust name collisions if paths are not scoped exactly as expected.

## Test/Build Signals
- Source snapshot has 6 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
