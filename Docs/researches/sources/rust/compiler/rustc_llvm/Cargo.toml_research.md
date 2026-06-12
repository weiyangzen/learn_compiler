# Research: sources/rust/compiler/rustc_llvm/Cargo.toml

## Purpose

This manifest defines the `rustc_llvm` crate, which provides Rust bindings and C++ wrapper integration for LLVM inside rustc. It declares the crate metadata, runtime dependency on `libc`, build-script dependencies, and a feature used to skip C++ wrapper compilation for check-only workflows.

## Important APIs and Data Structures

- Package metadata sets `name = "rustc_llvm"`, `version = "0.0.0"`, and `edition = "2024"`.
- Runtime dependencies contain `libc = "0.2.73"`.
- Build dependencies contain pinned `cc = "=1.2.16"` and `shlex = "1.3.0"`.
- Feature `check_only = []` is used by `./x.py check --compile-time-deps` to avoid building the C++ LLVM wrapper code.
- Tidy alphabetical markers surround dependency and feature lists.

## Control Flow

The manifest has no runtime control flow. Cargo reads it to decide that `build.rs` must run, which dependencies are available to the build script, and whether the `check_only` feature is active.

## Dependencies

- `libc` supports low-level FFI types and platform interop in the Rust side of the crate.
- `cc` compiles C++ files under `llvm-wrapper` from `build.rs`; it is pinned because the comment notes frequent `cc` updates can break builds.
- `shlex` lets `build.rs` parse quoted `llvm-config` output and linker flags.
- The crate implicitly depends on an LLVM installation or in-tree LLVM build exposed through environment variables consumed by `build.rs`.

## Integration Points

- `build.rs` is the manifest's primary integration point with LLVM: Cargo invokes it before compiling the crate.
- Rust modules in `rustc_llvm/src` link against the C++ wrapper library built from `llvm-wrapper`.
- Bootstrap and `x.py` workflows can enable `check_only` to make metadata checks avoid native LLVM wrapper compilation.
- Tidy tooling checks the alphabetical dependency regions.

## Risks

- Updating `cc` can change native compiler invocation, C++ defaults, or rebuild behavior; the pinned version is intentionally conservative.
- Removing `shlex` would require replacing quoted path parsing in `build.rs`.
- Misusing `check_only` can hide C++ build failures during check workflows, so real build/test coverage must still compile the wrapper.
- Manifest ordering or feature changes can fail tidy or bootstrap expectations.

## Test and Build Signals

- `cargo check -p rustc_llvm --features check_only` or the bootstrap equivalent should skip C++ wrapper compilation.
- Full rustc bootstrap builds should run `build.rs`, compile the LLVM wrapper C++ files, and link LLVM libraries successfully.
- Tidy validates dependency ordering and comments around the manifest sections.
