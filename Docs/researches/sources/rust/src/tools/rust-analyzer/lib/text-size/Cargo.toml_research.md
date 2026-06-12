# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/Cargo.toml

## Purpose
This manifest defines the `text-size` crate, which provides compact newtypes for text offsets and ranges.

## Important APIs/Data Structures
The package is version `1.1.1`, edition 2024, and publishes documentation metadata. It declares optional `serde` support, dev-dependencies for `serde_test` and `static_assertions`, and a feature-gated integration test named `serde`.

## Control Flow
Cargo uses the optional `serde` dependency to compile `src/serde_impls.rs`. The `serde` test target runs only when that feature is enabled.

## Dependencies
Runtime dependency is optional `serde` with default features disabled. Dev dependencies are `serde_test` and `static_assertions`.

## Integration Points
`src/lib.rs` exposes `TextSize`, `TextRange`, and `TextLen`. Workspace lints are inherited through `[lints] workspace = true`.

## Risks
The crate is intentionally small and low-dependency. Enabling serde changes public trait impl availability and should be validated separately.

## Test/Build Signals
Run `cargo test -p text-size` for core behavior and `cargo test -p text-size --features serde` for serialization behavior.
