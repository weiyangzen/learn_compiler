# Research: sources/rust-clippy/tests/ui/wildcard_imports_2021.rs

## Purpose
Revisioned edition 2018 and 2021 variant of wildcard import coverage to ensure suggestions remain correct under modern module paths.

## Important APIs/Data Structures
Primary lint: `clippy::wildcard_imports`. Uses the same local module and helper-crate surfaces as the 2015 file, adapted to edition path rules.

## Control Flow
Revision attributes run the file twice. Wildcard imports in top-level, functions, nested imports, formatting edge cases, and `super` modules are marked for diagnostics.

## Dependencies
Depends on `wildcard_imports_helper.rs`, revision-specific edition settings, and Rust import resolution.

## Integration Points
Ensures the lint handles both 2018 and 2021 path semantics without regressing prelude and test exceptions.

## Risks
Edition differences can cause incorrect replacement paths or missing imports.

## Test/Build Signals
`//@revisions` with edition annotations expands the UI matrix for this file.
