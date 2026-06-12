# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/rustc-clif.rs

## Purpose

`rustc-clif.rs` is the rustc wrapper compiled into `dist` to invoke rustc with the cg_clif backend and generated sysroot.

## Important APIs/Data Structures

Important logic includes sysroot discovery from executable location, backend dylib path construction, optional `BUILTIN_BACKEND`, panic-abort flags when unwinding support is disabled, conditional `--sysroot` injection, and compile-time `RUSTC` or `TOOLCHAIN_NAME` selection.

## Control Flow

The wrapper collects user args, prepends backend and sysroot flags unless no args were passed or a sysroot was already specified, then `exec`s rustc on Unix or spawns it on non-Unix platforms.

## Dependencies

Dependencies include compile-time environment from `build_sysroot.rs`, the backend dylib in `dist/lib`, rustup/rustc, OS dynamic-library naming constants, and support-panic-unwind cfg.

## Integration Points

It integrates with `build_sysroot.rs`, tests, user direct rustc invocations, rust fork setup, and cargo-clif's lower-level behavior.

## Risks

Risks include moved wrappers breaking sysroot discovery, duplicate or missing sysroot flags, backend path construction mismatches, and differing process replacement semantics across platforms.

## Test/Build Signals

Signals are `dist/bin/rustc-clif --version` or example compilation showing rustc behavior with cg_clif flags, and user-specified `--sysroot` being respected.
