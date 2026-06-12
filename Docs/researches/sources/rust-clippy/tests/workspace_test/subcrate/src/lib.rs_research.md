# Research: sources/rust-clippy/tests/workspace_test/subcrate/src/lib.rs

## Purpose
Minimal subcrate library fixture.

## Important APIs/Data Structures
Contains no public API beyond an empty library file.

## Control Flow
No control flow; build behavior comes from its dependency on `path_dep`.

## Dependencies
Depends indirectly on `path_dep` through the manifest.

## Integration Points
Allows workspace tests to isolate dependency linting rather than local crate linting.

## Risks
Adding linting code here could obscure the dependency-filtering assertion.

## Test/Build Signals
Should compile cleanly when `path_dep` is not linted.
