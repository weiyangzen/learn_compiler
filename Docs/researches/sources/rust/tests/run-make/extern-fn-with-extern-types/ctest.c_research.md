# Research: sources/rust/tests/run-make/extern-fn-with-extern-types/ctest.c

## Purpose
This C fixture belongs to the `extern-fn-with-extern-types` run-make test and supplies the native side of the extern fn with extern types scenario for compilation, linking, or ABI interaction with Rust. The file has 16 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <stdio.h>`; `#include <stdint.h>`; `typedef struct data {`

## Important APIs/Data Structures
- include `<stdio.h>`
- include `<stdint.h>`
- C function/prototype `data_create`
- C function/prototype `data_get`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- C/C++ include `<stdio.h>`
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
