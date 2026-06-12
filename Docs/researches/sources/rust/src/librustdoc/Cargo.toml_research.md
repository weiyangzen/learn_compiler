# Research: sources/rust/src/librustdoc/Cargo.toml

## Purpose
This manifest defines the `rustdoc` library crate inside the Rust source tree. It declares the crate edition, build script, library path, dependencies, feature flags, and rust-analyzer metadata.

## Important APIs/data structures
The package is named `rustdoc`, version `0.0.0`, edition `2024`, with `build = "build.rs"` and `[lib] path = "lib.rs"`. Dependencies include rendering, parsing, serialization, markdown, indexing, tracing, and utility crates such as `askama`, `pulldown-cmark-escape`, `serde`, `serde_json`, `regex`, `indexmap`, `smallvec`, and `rustdoc-json-types`. Build dependencies are `sha2` and `minifier`; dev dependency is `expect-test`; feature `jemalloc` is declared empty.

## Control flow
Cargo reads this manifest, runs `build.rs`, compiles dependencies, and builds `lib.rs` as the crate root. The tidy alphabetical comments mark the dependency list region that repository tooling likely checks for ordering.

## Dependencies
The crate depends on external crates from the workspace or registry and a path dependency on `../rustdoc-json-types`. `[package.metadata.rust-analyzer] rustc_private = true` signals that rust-analyzer should allow compiler-private crates used by rustdoc.

## Integration points
This manifest integrates rustdoc with Cargo, bootstrap, rust-analyzer, Askama template compilation, static asset hashing/minification through `build.rs`, and JSON output types through the path dependency.

## Risks
Version pins and default-feature choices affect bootstrap reproducibility and binary size. The `stringdex = "=0.0.6"` exact pin is intentionally strict and may require deliberate updates. Changing dependency order can trip tidy policy.

## Test/build signals
Build validation is compiling `librustdoc` through the Rust bootstrap or Cargo in the appropriate compiler environment. Tidy should check dependency ordering, and rustdoc tests exercise the manifest through normal tool builds.
