# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/cargo-clif.rs

## Purpose

`cargo-clif.rs` is the cargo wrapper compiled into `dist` so cargo builds can use the cg_clif backend and sysroot transparently.

## Important APIs/Data Structures

Important logic includes sysroot discovery from `current_exe`, rustflag construction for panic mode, backend selection via `BUILTIN_BACKEND` or the local dylib path, `--sysroot` injection, rustup toolchain selection via `TOOLCHAIN_NAME`, `CARGO` compile-time override, `cargo clif` recursion avoidance, and a special `jit` subcommand.

## Control Flow

The wrapper collects user args, rewrites `cargo clif` to avoid recursion, rewrites `cargo-clif jit ...` into `cargo rustc ... -- -Zunstable-options -Cllvm-args=jit-mode`, merges existing rustflags using `shared_utils`, and `exec`s cargo on Unix or spawns it elsewhere.

## Dependencies

Dependencies include `build_system/shared_utils.rs` via `include!`, compile-time environment set by `build_sysroot.rs`, the backend dylib in `dist/lib`, rustup/cargo, and Cargo's encoded rustflag environment.

## Integration Points

It integrates with the distributed sysroot produced by `build_sysroot.rs`, user cargo workflows, tests, benchmarks, and JIT examples.

## Risks

Risks include incorrect sysroot discovery when moved, malformed rustflags, recursion through cargo subcommand mode, JIT argument rewriting surprises, and platform differences between `exec` and spawn.

## Test/Build Signals

Signals are `dist/bin/cargo-clif build`, `cargo clif build`, and `cargo-clif jit` invoking cargo with expected backend/sysroot flags and preserving user rustflags.
