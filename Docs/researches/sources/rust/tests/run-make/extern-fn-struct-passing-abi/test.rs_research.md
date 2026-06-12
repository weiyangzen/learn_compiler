# Research: sources/rust/tests/run-make/extern-fn-struct-passing-abi/test.rs

## Purpose
This Rust binary entry point belongs to the `extern-fn-struct-passing-abi` run-make test and supplies Rust code used to exercise the extern fn struct passing abi behavior under the local rmake script. The file has 163 lines and uses an explicit extern ABI. Initial content cues: `#[derive(Clone, Copy, Debug, PartialEq)]`; `#[repr(C)]`; `struct Rect {`

## Important APIs/Data Structures
- function `byval_rect`
- function `byval_many_rect`
- function `byval_rect_floats`
- function `byval_rect_with_float`
- function `byval_rect_with_many_huge`
- function `byval_rect_with_many_huge64`
- function `split_rect`
- function `split_rect_floats`
- function `split_rect_with_floats`
- function `split_and_byval_rect`
- function `split_ret_byval_struct`
- function `sret_byval_struct`
- function `sret_split_struct`
- function `huge_struct`
- function `huge64_struct`
- function `float_point`
- function `float_one`
- function `int_odd`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- crate/item attribute `#[link(name = "test", kind = "static")]`
- attribute `#[link(name = "test", kind = "static")]`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.c`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
