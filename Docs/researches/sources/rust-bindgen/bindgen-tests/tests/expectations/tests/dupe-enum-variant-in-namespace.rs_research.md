# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/dupe-enum-variant-in-namespace.rs

## Purpose
Checks duplicate enum variant spellings inside namespaces, including generated associated constants for disambiguated variants.

## Important APIs/Data Structures
- Enums: `Bar`.
- Constants: `Foo1`, `Foo3`.
- Modules: `root`, `foo`.
- Derive coverage includes `Debug`, `Copy`, `Clone`, `Hash`, `PartialEq`, `Eq`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- only Rust core language items emitted by bindgen.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `dupe-enum-variant-in-namespace.rs`.
- Generated modules preserve or intentionally flatten C++ namespace structure for downstream Rust path resolution.

## Risks
- Namespace flattening or merging can cause Rust name collisions if paths are not scoped exactly as expected.

## Test/Build Signals
- Source snapshot has 22 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
