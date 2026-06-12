# Research: sources/rustc_codegen_gcc/tests/cross_lang_lto/add.c

## Purpose

This C file provides the foreign function used by the cross-language LTO smoke test.

## Important APIs and Data Structures

The important API is `uint32_t my_add(uint32_t a, uint32_t b)`, declared in `<stdint.h>` terms so its ABI matches Rust `u32`.

## Control Flow

`my_add` returns `a + b`; the comments in the Rust main file describe compiling it with `gcc -c -flto` and archiving it into `libadd.a`.

## Dependencies

It depends on a C compiler, standard integer typedefs, and the archive/linker setup that exposes `my_add` to Rust.

## Integration Points

It integrates with `src/main.rs` through `#[link(name="add")]` and with GCC linker-plugin LTO through the archived object file.

## Risks

The risk is ABI or symbol-name mismatch, missing `-flto`, or archive construction that prevents the Rust link from seeing the C object.

## Test and Build Signals

The signal is a release run that links the C archive and prints `42` from `my_add(30, 12)`.
