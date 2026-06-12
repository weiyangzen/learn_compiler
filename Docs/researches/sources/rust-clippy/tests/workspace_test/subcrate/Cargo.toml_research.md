# Research: sources/rust-clippy/tests/workspace_test/subcrate/Cargo.toml

## Purpose
Manifest for the subcrate that depends on `path_dep`.

## Important APIs/Data Structures
Defines package `subcrate` and a relative path dependency on `../path_dep`.

## Control Flow
Cargo builds this member when selected by `workspace.rs` tests.

## Dependencies
Depends on the path dependency fixture.

## Integration Points
Primary package used to compare Clippy with and without `--no-deps`.

## Risks
Changing the dependency path breaks the workspace test.

## Test/Build Signals
Validated by integration tests invoking `cargo clippy -p subcrate`.
