# Research: sources/rust/src/tools/rust-analyzer/crates/ide/Cargo.toml

## Purpose
This manifest defines the `ide` crate, the user-facing rust-analyzer API layer that aggregates navigation, annotations, docs, macro expansion, file structure, and other IDE features.

## Important APIs/Data Structures
- Package metadata declares the crate name, version, repository, description, edition, license, authors, and Rust version from workspace settings.
- `[lib] doctest = false` disables doctest execution for this library.
- `[dependencies]` lists external crates used by IDE features and local rust-analyzer crates such as `ide-db`, `hir`, `ide-assists`, `ide-completion`, `ide-diagnostics`, and `ide-ssr`.
- The target-specific `toolchain` dependency is enabled outside wasm/emscripten, matching features such as rustfmt-backed macro formatting.

## Control Flow
Cargo uses this file to resolve compile units, feature flags, lint settings, and test-only dependencies. The `in-rust-tree` feature is declared but empty, allowing callers to use it as a configuration marker.

## Dependencies
External dependencies include markdown/link tooling (`pulldown-cmark`, `pulldown-cmark-to-cmark`, `url`), collections/utilities (`itertools`, `arrayvec`, `smallvec`, `triomphe`, `nohash-hasher`), tracing/profiling helpers, and `rustc_apfloat`. Dev dependencies add `expect-test`, `test-utils`, and `test-fixture`.

## Integration Points
The manifest enforces the comment that IDE should depend only on top-level `hir`, with lower HIR APIs re-exported through `hir` when needed. Workspace lints apply through `[lints] workspace = true`.

## Risks
Adding direct dependencies on `hir-*` subcrates would violate the crate boundary documented here. Toolchain-dependent code must remain guarded for wasm/emscripten targets because `toolchain` is target-specific.

## Test/Build Signals
Successful signals are Cargo metadata resolution, `cargo check -p ide`, and `cargo test -p ide`. Feature-gated and target-specific paths should compile both with native targets and with non-toolchain targets where possible.
