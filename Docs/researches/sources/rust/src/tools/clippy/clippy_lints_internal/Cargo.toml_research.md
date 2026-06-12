# Research: sources/rust/src/tools/clippy/clippy_lints_internal/Cargo.toml

## Purpose
This manifest defines the `clippy_lints_internal` crate, an internal Clippy lint crate used for enforcing Clippy development conventions.

## Important APIs/Data Structures
- Package metadata: name `clippy_lints_internal`, version `0.0.1`, edition `2024`.
- Dependencies: local `clippy_config` and `clippy_utils`, plus `itertools`, `regex`, and `rustc-semver`.
- `package.metadata.rust-analyzer.rustc_private = true` indicates use of rustc private APIs.

## Control Flow
Cargo uses this file to resolve dependencies and crate metadata. There is no executable control flow in the manifest.

## Dependencies
The manifest ties the internal crate to sibling Clippy crates and external helper crates. The rust-analyzer metadata is necessary because the crate depends on compiler internals.

## Integration Points
This crate participates in the Clippy workspace/tool build. Its dependency set supports internal lint implementations such as regex-based documentation checks and rustc-version logic.

## Risks
Version or path drift in sibling crates will break workspace builds. Using `rustc_private` means the crate is coupled to compiler internals and must track rustc changes.

## Test/Build Signals
Primary signals are `cargo check`/workspace build success for Clippy internal crates and rust-analyzer recognition of rustc-private usage.
