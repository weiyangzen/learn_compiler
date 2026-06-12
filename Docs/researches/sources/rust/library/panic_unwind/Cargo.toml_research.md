# Research: sources/rust/library/panic_unwind/Cargo.toml

## Purpose

`Cargo.toml` defines the `panic_unwind` runtime crate, which implements Rust panics by stack unwinding on supported targets.

## Important APIs and Data Structures

- Package metadata names the crate `panic_unwind`, version `0.0.0`, edition `2024`, and describes unwind-backed panic handling.
- `[lib]` disables crate-local tests, benches, and docs.
- Core dependencies are local `alloc`, workspace `core`, and local `unwind`.
- `libc` is included for non-MSVC-style targets except `all(windows, target_env = "msvc")`.
- The manifest configures the `emscripten_wasm_eh` cfg as an expected custom cfg.

## Control Flow

Cargo resolves this crate and its conditional dependencies before `src/lib.rs` selects the actual backend module with `cfg_select!`. The manifest-level cfgs ensure the selected backend has the external ABI crates it expects.

## Dependencies

The crate depends on Rust library workspace crates and the `unwind` abstraction. Most non-MSVC backends also require `libc` types or C ABI declarations.

## Integration Points

This manifest integrates `panic_unwind` as the standard unwind panic runtime. It is selected when Rust builds need `-C panic=unwind` semantics and provides the symbols consumed by compiler-generated panic and `catch_unwind` paths.

## Risks

Incorrect `libc` cfgs can break backend compilation, while missing `unexpected_cfgs` configuration can create noisy or failing lint output for Emscripten wasm EH. Enabling test/doc modes for this runtime crate may not match how the standard library build expects panic runtimes to compile.

## Test and Build Signals

Successful builds across representative targets are the main signal: Unix-like/libunwind, Emscripten, MSVC, Miri, and unsupported dummy targets. Cargo check should not warn unexpectedly for `emscripten_wasm_eh`.
