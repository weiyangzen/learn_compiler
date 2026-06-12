# Research: sources/rust/src/tools/rustfmt/Cargo.toml

## Purpose
This manifest defines the main rustfmt package, named `rustfmt-nightly`, and declares the binaries, feature flags, dependencies, and rust-analyzer metadata used to build rustfmt in this source tree.

## Important APIs/Data Structures
It exposes four binaries: `rustfmt` from `src/bin/main.rs`, `cargo-fmt` from `src/cargo-fmt/main.rs`, `rustfmt-format-diff`, and `git-rustfmt`. Features include `cargo-fmt`, `rustfmt-format-diff`, and `generic-simd`, with defaults enabling the cargo and diff binaries. Dependencies cover CLI parsing, config serialization, metadata discovery, diagnostics, formatting helpers, tracing, TOML parsing, Unicode processing, and the local `rustfmt-config_proc_macro` path crate.

## Control Flow
Cargo reads this manifest to choose binary targets and features, then invokes `build.rs` before compiling targets. Feature selection controls whether optional binaries are included in the default build.

## Dependencies
Notable dependencies are `clap`, `getopts`, `cargo_metadata`, `serde`, `toml`, `tracing`, `ignore`, `regex`, `unicode-*`, `annotate-snippets`, and `semver`. Rustc private dependencies are intentionally not declared because they come from the sysroot.

## Integration Points
The binary paths connect directly to the CLI entrypoints researched in this group. The path dependency integrates the procedural macros used by rustfmt config code and tests.

## Risks
The crate depends on `rustc_private` and therefore is tied to compiler internals and channel behavior. Feature comments also show CI sensitivity around SIMD support in `bytecount`.

## Test/Build Signals
`cargo build --locked`, `cargo build --all-features` on nightly, and `cargo test` validate this manifest. `cargo install --path . --force --locked` validates packaging behavior.
