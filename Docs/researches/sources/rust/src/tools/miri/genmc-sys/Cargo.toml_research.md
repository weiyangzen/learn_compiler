# Research: sources/rust/src/tools/miri/genmc-sys/Cargo.toml

## Purpose
This manifest defines `genmc-sys`, the Rust/C++ FFI support crate that lets Miri integrate with the GenMC model checker on supported Linux targets.

## Important APIs/Data Structures
The package is edition 2024 and depends on `cxx` with C++20 support. Build dependencies are `cc`, `cmake`, `git2`, and `cxx-build` with parallel support. Feature `check_only` disables expensive build-script work.

## Control Flow
Cargo compiles `build.rs`, which either exits early for `check_only` or downloads/uses GenMC, builds it with CMake, builds the CXX bridge, and emits link directives.

## Dependencies
Runtime FFI depends on `cxx`. Build-time dependencies provide C++ compilation, CMake orchestration, Git checkout/fetch, and generated bridge compilation.

## Integration Points
The main Miri manifest optionally depends on this crate through feature `genmc` on Linux 64-bit little-endian targets. `check_only` is propagated from Miri's `check_only` feature.

## Risks
Native build requirements are substantial: CMake, a C++23-capable compiler, Git network access unless `GENMC_SRC_PATH` is set, and static library compatibility. The feature is target-gated to reduce unsupported use.

## Test/Build Signals
Building Miri with `--features genmc` validates this manifest, while `--features check_only` validates Rust-side type checking without native compilation.
