# Research: sources/rust/src/tools/rustfmt/tests/cargo-fmt/source/divergent-crate-dir-names/dependency-dir-name/subdep-dir-name/src/lib.rs

## Purpose
Rust source fixture for cargo-fmt integration tests. It provides a tiny crate target or dependency source used to validate package discovery, path dependencies, and formatting behavior.

## Important APIs/Data Structures
The visible surface is `sub_test_that_works`, `tests`. The exact formatting is more important than runtime behavior.

## Control Flow
`cargo fmt` is run against the surrounding Cargo fixture. Cargo selects this file as a package target, then rustfmt parses and formats it as part of the command test.

## Dependencies
Depends on the adjacent `Cargo.toml` and any path dependency manifests in the fixture tree.

## Integration Points
Integrates with `tests/cargo-fmt/main.rs`, especially tests around divergent directory/package names and workspace/path dependency traversal.

## Risks
Renaming directories, packages, or target files can remove the edge case under test. Over-formatting the source manually can also reduce its usefulness as a formatting fixture.

## Test/Build Signals
Signal is cargo-fmt formatting the intended file set without unexpected dependency traversal or omissions.
