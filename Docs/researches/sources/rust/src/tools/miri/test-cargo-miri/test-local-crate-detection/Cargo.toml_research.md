# Research: sources/rust/src/tools/miri/test-cargo-miri/test-local-crate-detection/Cargo.toml

## Purpose
This manifest is part of the cargo-miri fixture set. It defines package `test-local-crate-detection`, version `0.1.0`, edition `2021` and shapes how Cargo builds or tests the fixture at `sources/rust/src/tools/miri/test-cargo-miri/test-local-crate-detection` under Miri.

## Important APIs/Data Structures
Important data is TOML package/workspace metadata and dependency tables. Notable entries: No dependency entries are declared in the listed manifest content.

## Control Flow
Cargo consumes this file before any Rust code in the fixture runs. Workspace membership, target declarations, crate types, build dependencies, and dev dependencies determine which host artifacts and target artifacts cargo-miri must build.

## Dependencies
Dependencies are the crates and path members named in the manifest; the file also depends on Cargo manifest semantics rather than Rust runtime APIs.

## Integration Points
Integrated by cargo-miri integration test runner. It is a build graph input, so cargo-miri behavior is tested through package selection, target discovery, dependency resolution, and host/target separation.

## Risks
Manifest drift can accidentally remove the behavior being tested, change package selection, or make output references unstable. Path dependencies are especially sensitive because they decide whether code is treated as local crate code or external dependency code.

## Test/Build Signals
Build signal is successful `cargo miri` resolution for this package. Test signal is the surrounding cargo-miri runner observing expected stdout/stderr and target directory layout.
