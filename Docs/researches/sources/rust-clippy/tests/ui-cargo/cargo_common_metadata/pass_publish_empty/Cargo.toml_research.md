# Research: sources/rust-clippy/tests/ui-cargo/cargo_common_metadata/pass_publish_empty/Cargo.toml

## Purpose
Cargo manifest fixture for cargo_common_metadata cargo lint, validating package metadata such as license, description, repository, categories, keywords, and publish settings. Package `cargo_common_metadata_pass_publish_empty` version `0.1.0` with edition `unspecified`.

## Important APIs/Data Structures
Important structures are Cargo sections/keys: package, workspace. Package metadata, dependencies, features, workspace fields, and publish/rust-version settings are the test data.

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
