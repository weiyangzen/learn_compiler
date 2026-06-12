# Research: sources/rust/tests/run-make/extern-fn-explicit-align/test.rs

## Purpose
This Rust binary entry point belongs to the `extern-fn-explicit-align` run-make test and supplies Rust code used to exercise the extern fn explicit align behavior under the local rmake script. The file has 89 lines and uses an explicit extern ABI. Initial content cues: `use std::ffi::{CStr, c_char};`; `use std::ptr::null_mut;`; `#[repr(C)]`

## Important APIs/Data Structures
- function `many_args`
- function `main`
- struct `BoolAndU32`
- struct `TwoU64s`
- struct `WrappedU64s`
- struct `LowerAlign`
- struct `Packed`
- const `STRING`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[link(name = "test", kind = "static")]`
- Rust `use std::ffi::{CStr, c_char}`
- Rust `use std::ptr::null_mut`
- attribute `#[link(name = "test", kind = "static")]`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.c`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
