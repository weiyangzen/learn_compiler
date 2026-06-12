# Research: sources/rust/src/tools/rust-analyzer/crates/paths/Cargo.toml

## Purpose
Cargo manifest for the `paths` helper crate that provides typed UTF-8 absolute and relative path wrappers.

## Important APIs/Data Structures
Declares package metadata, disables doctests for the library, depends on `camino`, and exposes feature `serde1` forwarding to `camino/serde1`.

## Control Flow
Build metadata only; Cargo resolves workspace versions, lints, authors, license, and rust-version from the workspace.

## Dependencies
External dependency is `camino`; workspace lint and metadata tables supply shared configuration.

## Integration Points
The crate is used by rust-analyzer components, including proc-macro-api, to avoid mixing absolute/relative path contracts.

## Risks
Changing feature names or dependency feature forwarding can break serde support for path wrappers in downstream crates.

## Test/Build Signals
Validated by workspace cargo check/test for crates depending on `paths`, especially `proc-macro-api` with `features = ["serde1"]`.
