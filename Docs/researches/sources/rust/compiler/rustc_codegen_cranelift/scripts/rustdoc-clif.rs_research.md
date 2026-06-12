# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/rustdoc-clif.rs

## Purpose

`rustdoc-clif.rs` is the rustdoc wrapper that mirrors `rustc-clif` behavior for documentation builds using the cg_clif sysroot/backend.

## Important APIs/Data Structures

Important logic is sysroot discovery, backend dylib or builtin backend selection, panic-abort flag insertion, conditional `--sysroot` injection, and compile-time `RUSTDOC` or rustup `TOOLCHAIN_NAME` selection.

## Control Flow

The wrapper builds an argument list around user-provided rustdoc args, clears injected args when no user args are given to preserve help behavior, then `exec`s or spawns rustdoc.

## Dependencies

Dependencies include `build_sysroot.rs` compile-time environment, the backend dylib in `dist/lib`, rustdoc, rustup, and platform dynamic-library naming.

## Integration Points

It integrates with cargo documentation flows through `CargoProject` and `cargo-clif`, plus rust fork tests that expect a rustdoc binary.

## Risks

Risks are the same wrapper-layout issues as `rustc-clif`, plus rustdoc-specific sensitivity to sysroot and backend flags. Documentation builds may exercise code paths not covered by normal compilation.

## Test/Build Signals

Signals are successful `dist/bin/rustdoc-clif --version` and cargo/rustdoc commands using the generated sysroot without missing-backend errors.
