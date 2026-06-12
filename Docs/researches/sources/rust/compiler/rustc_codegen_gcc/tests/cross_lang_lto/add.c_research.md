# Research: sources/rust/compiler/rustc_codegen_gcc/tests/cross_lang_lto/add.c

## Purpose

`add.c` supplies the C side of the cross-language LTO smoke test. It defines a simple `int add(int a, int b)` function that Rust calls through an extern declaration.

## Important APIs/Data Structures

The API is the C function `add`. The data contract is the C `int` ABI, which must match Rust's `c_int` or `i32` use in the adjacent Rust source for the tested target.

## Control Flow

The C file is compiled separately, typically with `gcc -c -flto add.c -ffat-lto-objects`, then archived or linked so the Rust crate can resolve `add` at link time.

## Dependencies

Dependencies are the system GCC toolchain, C ABI for `int`, and the Rust test crate's `#[link(name="add")]` declaration.

## Integration Points

It integrates with `cross_lang_lto/src/main.rs` as the foreign definition that linker-plugin LTO should see alongside Rust-generated code.

## Risks

Risks include ABI mismatch, not compiling the C object with compatible LTO flags, or the linker finding a stale library/object instead of the freshly built one.

## Test/Build Signals

Signals are a successful C compile with `-flto`, successful Cargo run under `-Clinker-plugin-lto`, and Rust printing/asserting the expected addition result.
