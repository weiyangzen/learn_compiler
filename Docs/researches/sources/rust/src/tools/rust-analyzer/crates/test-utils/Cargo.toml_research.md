# Research: sources/rust/src/tools/rust-analyzer/crates/test-utils/Cargo.toml

## Purpose
Cargo manifest for the lightweight `test-utils` crate, which provides common rust-analyzer testing helpers.

## Important APIs/data structures
Defines package metadata, disables doctests for the library, and uses workspace lint/edition/license/rust-version settings.

## Control flow
Cargo resolves and builds this crate for tests. The manifest itself has no runtime flow.

## Dependencies
Uses a small dependency set: `dissimilar`, `text-size`, `rustc-hash`, `paths`, `stdx`, and `profile`.

## Integration points
Many crates use `test-utils` for fixture parsing, text diffs, marker extraction, path helpers, and benchmark data.

## Risks
The manifest comments note that new dependencies here affect broad test compile time.

## Test/build signals
Successful workspace test builds and downstream test compilation validate this manifest.
