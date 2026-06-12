# Research: sources/rust-clippy/clippy_lints/Cargo.toml

## Purpose
This manifest defines the `clippy_lints` crate, the main crate containing Clippy lint implementations and registration metadata.

## Important APIs/data structures
The package section sets name, version, metadata, and edition. Dependencies include local crates `clippy_config`, `clippy_utils`, and `declare_clippy_lint`; external crates such as `cargo_metadata`, `itertools`, `regex-syntax`, `serde`, `semver`, `toml`, and Unicode helpers; and dev dependency `walkdir`.

## Control flow
Cargo uses this manifest to build the lint crate with rustc-private support declared in package metadata. The `[lints.rust.unexpected_cfgs]` block configures checking for `cfg(bootstrap)`.

## Dependencies
The crate depends heavily on local Clippy helper crates and rustc internals enabled through `rustc_private` metadata for rust-analyzer.

## Integration points
The source files in `clippy_lints/src` compile under this manifest and are registered through generated lint lists.

## Risks
Dependency versions and local path crates must remain compatible with the pinned toolchain. Manifest version is also touched by release tooling.

## Test/build signals
Successful `clippy_lints` compilation and workspace tests validate dependency compatibility.
