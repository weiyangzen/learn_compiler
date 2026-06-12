# Research: sources/rust/src/tools/miri/test-cargo-miri/Cargo.toml

## Purpose
This manifest is part of the cargo-miri fixture set. It defines package `cargo-miri-test`, version `0.1.0`, edition `2024` and shapes how Cargo builds or tests the fixture at `sources/rust/src/tools/miri/test-cargo-miri` under Miri.

## Important APIs/Data Structures
Important data is TOML package/workspace metadata and dependency tables. Notable entries: workspace: members = ["subcrate", "issue-1567", "exported-symbol-dep", "test-local-crate-detection"]; workspace: exclude = ["no-std-smoke"] # it wants to be panic="abort"; dependencies: byteorder = "1.0"; dependencies: exported_symbol = { path = "exported-symbol" }; dependencies: proc_macro_crate = { path = "proc-macro-crate" }; dependencies: issue_1567 = { path = "issue-1567" }; dependencies: issue_1691 = { path = "issue-1691" }; dependencies: issue_1705 = { path = "issue-1705" }; dependencies: issue_rust_86261 = { path = "issue-rust-86261" }; dev-dependencies: byteorder_2 = { package = "byteorder", version = "0.5" } # to test dev-dependencies behave as expected, with renaming; dev-dependencies: proc-macro2 = "1.0"; dev-dependencies: eyre = "0.6"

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
