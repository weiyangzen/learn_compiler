# Research: sources/rust/tests/run-make/extern-fn-struct-passing-abi/test.c

## Purpose
This C fixture belongs to the `extern-fn-struct-passing-abi` run-make test and supplies the native side of the extern fn struct passing abi scenario for compilation, linking, or ABI interaction with Rust. The file has 350 lines and touches dependency-file output. Initial content cues: `#include <assert.h>`; `#include <stdint.h>`; `struct Rect {`

## Important APIs/Data Structures
- include `<assert.h>`
- include `<stdint.h>`
- C function/prototype `byval_rect`
- C function/prototype `byval_many_rect`
- C function/prototype `byval_rect_floats`
- C function/prototype `byval_rect_with_float`
- C function/prototype `byval_rect_with_many_huge`
- C function/prototype `byval_rect_with_many_huge64`
- C function/prototype `split_rect`
- C function/prototype `split_rect_floats`
- C function/prototype `split_rect_with_floats`
- C function/prototype `split_and_byval_rect`
- C function/prototype `split_ret_byval_struct`
- C function/prototype `sret_byval_struct`
- C function/prototype `sret_split_struct`
- C function/prototype `huge_struct`
- C function/prototype `huge64_struct`
- C function/prototype `float_point`

## Control Flow
The native side uses assertions to turn ABI or value mismatches into process failure.

## Dependencies
- C/C++ include `<assert.h>`
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
