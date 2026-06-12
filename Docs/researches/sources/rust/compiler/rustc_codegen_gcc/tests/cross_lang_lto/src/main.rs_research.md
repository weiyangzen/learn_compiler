# Research: sources/rust/compiler/rustc_codegen_gcc/tests/cross_lang_lto/src/main.rs

## Purpose

`main.rs` is the Rust side of the cross-language LTO smoke test. It links to the C `add` symbol and calls it from Rust while using GCC linker-plugin LTO settings documented in the file comment.

## Important APIs/Data Structures

The important API is the unsafe extern C declaration `fn add(a: i32, b: i32) -> i32` under `#[link(name="add")]`. The executable's `main` calls this function and prints or checks the result.

## Control Flow

The intended flow is to compile `add.c` with GCC LTO flags, then run Cargo through the GCC backend wrapper with native library search path and linker-plugin-LTO flags. At runtime, `main` calls the foreign `add` function.

## Dependencies

Dependencies include the adjacent C object/library, Cargo package metadata, GCC as linker, rustc_codegen_gcc selected by `CG_RUSTFLAGS`/`y`, and the platform C ABI.

## Integration Points

This file integrates Rust codegen output with C LTO objects, exercising link-time compatibility rather than just Rust-only code generation.

## Risks

Risks include unresolved `add`, incompatible LTO object formats, incorrect linker selection, or ABI mismatch between Rust `i32` and C `int` on unusual targets.

## Test/Build Signals

Signals are successful `cargo run --release` with `-Clinker-plugin-lto -Clinker=gcc` and correct runtime output from the foreign call.
