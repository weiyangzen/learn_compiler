# Research: sources/rust/library/compiler-builtins/builtins-shim/Cargo.toml

## Purpose

This manifest exposes the real `compiler-builtins` sources through a shim package for out-of-tree testing. It avoids the rustc-tree `core` path dependency while keeping package metadata and feature behavior aligned with the manifest used inside rust-lang/rust.

## Important APIs/Data Structures

The package is named `compiler_builtins`, version `0.1.160`, with `links = "compiler-rt"`, a build script at `../compiler-builtins/build.rs`, and library source at `../compiler-builtins/src/lib.rs`. Features include `arch`, `c`, `compiler-builtins`, `mem`, `unmangled-names`, and `unstable-public-internals`.

## Control Flow

Cargo treats this shim as the workspace's `compiler_builtins` package for tests. Feature selection determines whether architecture-specific implementations, compiler-rt C code, unmangled runtime symbols, memory symbols, and unstable internal APIs are exposed.

## Dependencies

The only optional build dependency is `cc`, used for C compiler-rt integration behind feature `c`. The manifest depends on the adjacent real source tree, build script, and matching feature definitions.

## Integration Points

`builtins-test` depends on this package through the workspace dependency. CI and benchmarks exercise compiler-builtins implementation code through this shim. The comments state it must stay in sync with the rustc-tree manifest.

## Risks

Feature drift between this shim and the real compiler-builtins manifest can make out-of-tree tests validate a different crate shape than rustc uses. Enabling `unmangled-names` in normal tests can conflict with system intrinsics, so feature use must stay deliberate.

## Test/Build Signals

Successful `builtins-test` builds, benches, and CI target runs indicate the shim points at valid source and build script paths. Feature-specific builds with `c`, `compiler-builtins`, or `unstable-public-internals` are the main compatibility signals.
