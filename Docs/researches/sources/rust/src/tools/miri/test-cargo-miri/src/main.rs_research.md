# Research: sources/rust/src/tools/miri/test-cargo-miri/src/main.rs

## Purpose
This Rust source is part of the cargo-miri fixture. It provides code exercised by `cargo miri run`, `cargo miri test`, doctests, build-script propagation, proc-macro expansion, exported symbol lookup, or dependency handling depending on its package location.

## Important APIs/Data Structures
Important functions/items include `main`, `host_to_target_path`, `miri_host_to_target_path`, `dev_dependency`, `exported_symbol`, `exported_symbol`, `assoc_fn_as_exported_symbol`, `make_true`, `NoMangleStruct`, `no_mangle_generic`. Imports include `use std::env`, `use std::io::{self, BufRead}`, `use std::path::PathBuf`, `use byteorder::{BigEndian, ByteOrder}`. Directives: No compiletest directives are present.

## Control Flow
The file follows the fixture pattern for its package: entry points or tests set up a small scenario, call the relevant API, and rely on assertions, output, exported symbols, or harness expectations to validate behavior.

## Dependencies
Depends on the imports and package dependencies declared by the surrounding fixture manifests. For cargo-miri files, dependencies can be split between host build/proc-macro code and target code interpreted by Miri.

## Integration Points
Integrated by the cargo-miri runner, which invokes package, binary, test, doctest, subcrate, and proc-macro scenarios and compares outputs against references.

## Risks
The main risk is losing the narrow behavior the fixture is meant to cover by simplifying code, changing names used by exported-symbol tests, or altering output observed by reference comparisons.

## Test/Build Signals
Signals are successful cargo-miri build/run/test execution, expected stdout/stderr, and any local assertions in the file.
