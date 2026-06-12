# Research: sources/rust/src/tools/clippy/clippy_utils/Cargo.toml

## Purpose
This manifest defines the `clippy_utils` crate, which packages shared helper APIs used by Clippy lints.

## Important APIs/Data Structures
The `[package]` metadata sets name `clippy_utils`, version `0.1.97`, edition `2024`, repository, license, keywords, and categories. Dependencies include `arrayvec`, `itertools`, `rustc_apfloat`, and `serde` with derive support.

## Control Flow
Cargo interprets this file during build planning; it has no runtime control flow.

## Dependencies
The crate depends on regular crates.io libraries plus rustc-private crates referenced in source. `[package.metadata.rust-analyzer] rustc_private = true` tells rust-analyzer about that requirement. The `unexpected_cfgs` lint is configured to accept `cfg(bootstrap)`.

## Integration Points
Many files in this work item are modules inside this crate or consumers of it from `clippy_lints_internal`. The manifest is the dependency and tooling contract for those modules.

## Risks
Changing edition, rustc-private metadata, or dependency versions can affect every Clippy lint that imports `clippy_utils`. Removing `rustc_apfloat` before f16/f128 parsing is no longer needed would break current constant parsing code.

## Test/Build Signals
`cargo check`/rustc build of Clippy utilities validates manifest compatibility. Rust-analyzer behavior is also affected by the metadata entry.
