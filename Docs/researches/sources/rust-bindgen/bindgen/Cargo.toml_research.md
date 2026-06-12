# Research: sources/rust-bindgen/bindgen/Cargo.toml

## Purpose
`Cargo.toml` defines the core `bindgen` library crate metadata, dependencies, feature graph, build script, docs.rs behavior, and release automation hooks.

## Important APIs/Data Structures
- `[package]` names the crate `bindgen`, version `0.72.0`, and points the library to `lib.rs`.
- `[dependencies]` wires codegen, parsing, CLI, logging, regex, token, and clang bindings through workspace-managed versions.
- `[features]` defines public features such as `logging`, `static`, `libcpp`, `runtime`, and `experimental`.
- Internal features include `__cli`, `__testing_only_extra_assertions`, `__testing_only_libclang_9`, and `__testing_only_libclang_16`.
- `[package.metadata.release]` and replacement entries drive changelog updates during release.

## Control Flow
Cargo reads this manifest to build the `bindgen` library. The `build = "build.rs"` entry runs the local build script before crate compilation. Default features enable logging, prettyplease formatting support, and runtime libclang loading. Optional dependencies are activated only by their corresponding feature flags.

## Dependencies
- Core dependencies include `clang-sys`, `cexpr`, `proc-macro2`, `quote`, `regex`, `rustc-hash`, `shlex`, `syn`, `bitflags`, and `itertools`.
- Optional dependencies include `annotate-snippets`, `clap`, `clap_complete`, `log`, and `prettyplease`.
- `clang-sys` is compiled with the `clang_11_0` feature and receives additional static/runtime/libcpp behavior through bindgen features.
- Workspace settings provide lints, Rust version, edition, and most dependency versions.

## Integration Points
- The `__cli` feature is used by the separate bindgen CLI crate to expose command-line parsing support without forcing CLI dependencies on all library consumers.
- Testing-only features align the library with the integration test harness and libclang-specific expectation directories.
- docs.rs builds with `experimental` enabled, exposing experimental APIs in generated documentation.
- Release metadata integrates with repository-level changelog tooling.

## Risks
- Internal features are explicitly not intended for downstream users, but they are still visible Cargo feature names.
- Default `runtime` linking behavior affects libclang discovery and can change deployment requirements.
- Feature combinations around `static`, `libcpp`, and `runtime` can alter clang-sys linking behavior in platform-specific ways.

## Test/Build Signals
- `cargo build -p bindgen` consumes this manifest and runs `build.rs`.
- Feature-specific build signals include compiling optional CLI support, experimental diagnostics, static libclang linkage, or runtime libclang loading.
- The testing-only feature names are build signals used by bindgen's CI expectation matrix.
