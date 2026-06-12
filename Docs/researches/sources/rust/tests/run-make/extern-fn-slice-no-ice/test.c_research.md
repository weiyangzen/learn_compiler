# Research: sources/rust/tests/run-make/extern-fn-slice-no-ice/test.c

## Purpose
This C fixture belongs to the `extern-fn-slice-no-ice` run-make test and supplies the native side of the extern fn slice no ice scenario for compilation, linking, or ABI interaction with Rust. The file has 15 lines and touches dependency-file output. Initial content cues: `#include <stddef.h>`; `#include <stdint.h>`; `struct ByteSlice {`

## Important APIs/Data Structures
- include `<stddef.h>`
- include `<stdint.h>`
- C function/prototype `slice_len`
- C function/prototype `slice_elem`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- C/C++ include `<stddef.h>`
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
