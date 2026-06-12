# Research: sources/rustc_codegen_gcc/tests/cross_lang_lto/src/main.rs

## Purpose

This Rust binary drives the cross-language LTO test by linking a C archive and calling its exported addition function.

## Important APIs and Data Structures

Important items are `#[link(name="add")]`, the unsafe extern `my_add(a: u32, b: u32) -> u32`, and the documented `CG_RUSTFLAGS` command using `-Clinker-plugin-lto` and `gcc` as linker.

## Control Flow

`main` calls `my_add(30, 12)` inside unsafe code and prints the result.

## Dependencies

It depends on the sibling `add.c` object archive, Cargo, rustc with the GCC backend, and linker-plugin LTO support in GCC.

## Integration Points

It integrates with the `cross_lang_lto` manifest/lockfile and with failing run-make LTO coverage listed elsewhere in the requested files.

## Risks

Risks include missing native library search path, incorrect linker, LTO plugin incompatibility, or C/Rust ABI mismatch.

## Test and Build Signals

The signal is successful `y cargo run --release` with output `42` when the C archive is prepared as documented.
