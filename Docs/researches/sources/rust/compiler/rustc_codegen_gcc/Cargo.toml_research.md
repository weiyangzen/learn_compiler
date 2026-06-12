# Research: sources/rust/compiler/rustc_codegen_gcc/Cargo.toml

## Purpose
This manifest defines the `rustc_codegen_gcc` backend crate, its dylib output, test harness, features, dependencies, and build profiles.

## Important APIs/Data Structures
The package is edition 2024 and emits a `dylib`. The `lang_tests` test target uses a custom harness. Features define `master = ["gccjit/master"]` and default to `master`. Dependencies include `object`, `tempfile`, and `gccjit` with `dlopen`.

## Control Flow
Cargo uses this manifest to build the backend, run tests, and apply profile overrides. Dev builds optimize dependencies but not the backend crate itself; build scripts are kept unoptimized with no debuginfo.

## Dependencies
It depends on the `gccjit` Rust crate and libgccjit availability at runtime, plus rustc-private support through rust-analyzer metadata.

## Integration Points
The build system, CI, `./y.sh build`, clippy, and tests all consume this manifest. The dylib output path is later used as `-Zcodegen-backend`.

## Risks
The default `master` feature couples normal builds to gccjit master support. Dylib crate type is required for rustc backend loading. Profile changes can affect build/test iteration time.

## Test/Build Signals
Signals include successful `cargo rustc`, `cargo clippy --all-targets`, `cargo test`, and loading the generated `librustc_codegen_gcc` as a codegen backend.
