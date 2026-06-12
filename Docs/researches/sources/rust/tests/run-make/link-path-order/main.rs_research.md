# Research: sources/rust/tests/run-make/link-path-order/main.rs

## Purpose
This Rust binary entry point belongs to the `link-path-order` run-make test and supplies Rust code used to exercise the link path order behavior under the local rmake script. The file has 14 lines and uses an explicit extern ABI. Initial content cues: `use std::ffi::c_int;`; `#[link(name = "foo", kind = "static")]`; `extern "C" {`

## Important APIs/Data Structures
- function `should_return_one`
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[link(name = "foo", kind = "static")]`
- Rust `use std::ffi::c_int`
- attribute `#[link(name = "foo", kind = "static")]`

## Integration Points
Listed sibling integration files: `correct.c`, `rmake.rs`, `wrong.c`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
