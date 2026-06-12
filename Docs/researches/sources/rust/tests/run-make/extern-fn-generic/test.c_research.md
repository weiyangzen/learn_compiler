# Research: sources/rust/tests/run-make/extern-fn-generic/test.c

## Purpose
This C fixture belongs to the `extern-fn-generic` run-make test and supplies the native side of the extern fn generic scenario for compilation, linking, or ABI interaction with Rust. The file has 16 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <stdint.h>`; `typedef struct TestStruct {`; `uint8_t x;`

## Important APIs/Data Structures
- include `<stdint.h>`
- C function/prototype `callback`
- C function/prototype `call`
- C function/prototype `c`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`, `testcrate.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
