# Research: sources/rustfmt/tests/cargo-fmt/source/divergent-crate-dir-names/dependency-dir-name/subdep-dir-name/src/lib.rs

## Purpose
This source fixture belongs to a cargo-fmt integration scenario. It helps test formatting/check behavior across package names, crate directories, workspaces, path dependencies, or manifest-path invocation.

## Important APIs/Data Structures
- Symbols declared: sub_test_that_works, tests.
- Module/use relationships: none explicit.
- File size: 7 line(s).

## Control Flow
Any Rust control flow is secondary to the cargo-fmt traversal flow: Cargo metadata selects this crate or dependency, rustfmt formats/checks the file, and CLI tests inspect generated diffs or errors.

## Dependencies
The file depends on the adjacent `Cargo.toml` and any path dependencies declared in the fixture tree. Rust references inside the file are minimal and serve the crate graph scenario.

## Integration Points
It is reached by `tests/cargo-fmt/main.rs` through `--manifest-path`, workspace traversal, or path-dependency discovery.

## Risks
Renaming directories, package names, or making intentionally misformatted code formatted can remove the expected cargo-fmt output. Path-dependency fixtures are sensitive to locations above or outside the workspace root.

## Test/Build Signals
A passing signal is stable cargo-fmt check output mentioning the expected files or diagnostics. Failures appear as missing diffs, changed canonical paths, or Cargo metadata errors.
