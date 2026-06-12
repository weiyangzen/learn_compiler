# Research: sources/rust-clippy/tests/ui-cargo/multiple_crate_versions/fail/Cargo.lock

## Purpose
Cargo lockfile fixture for the multiple_crate_versions UI-cargo scenario.

## Important APIs/Data Structures
Important data structures are locked package records; packages include ansi_term, multiple_crate_versions, winapi, winapi, winapi-i686-pc-windows-gnu, winapi-x86_64-pc-windows-gnu. Versions and duplicate package names are the meaningful test data.

## Control Flow
Cargo reads the lockfile with the fixture manifest, then Clippy inspects dependency resolution to detect duplicate crate versions.

## Dependencies
Depends on Cargo.lock syntax and sibling manifest/source files in the fixture directory.

## Integration Points
Integrated by the UI-cargo harness for `multiple_crate_versions/fail`.

## Risks
Risks include lockfile format changes or dependency graph changes that stop producing the intended duplicate-version condition.

## Test/Build Signals
Signals come from the UI-cargo expected diagnostics for multiple crate versions.
