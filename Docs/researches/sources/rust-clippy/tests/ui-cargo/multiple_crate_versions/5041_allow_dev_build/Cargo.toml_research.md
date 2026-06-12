# Research: sources/rust-clippy/tests/ui-cargo/multiple_crate_versions/5041_allow_dev_build/Cargo.toml

## Purpose
Cargo manifest fixture for multiple_crate_versions detection and allow-list behavior. Package `multiple_crate_versions` version `0.1.0` with edition `unspecified`.

## Important APIs/Data Structures
Important structures are Cargo sections/keys: package, workspace, dependencies, dev-dependencies, build-dependencies. Package metadata, dependencies, features, workspace fields, and publish/rust-version settings are the test data.

## Control Flow
Cargo loads the manifest during the UI-cargo test. The Clippy cargo lint under test reads metadata through Cargo/rustc context and emits or suppresses diagnostics based on these fields.

## Dependencies
Depends on Cargo manifest semantics, any sibling source files, and optional sibling `clippy.toml` configuration.

## Integration Points
Integrated by `tests/compile-test.rs` via the UI-cargo suite; this manifest defines the crate boundary for its directory.

## Risks
Risks include Cargo metadata schema changes, resolver/version defaults changing, or edits that make the fixture fail before the intended Clippy lint runs.

## Test/Build Signals
Signals come from the UI-cargo test result and expected stderr/reference files for this scenario.
