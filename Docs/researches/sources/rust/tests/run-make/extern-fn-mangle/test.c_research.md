# Research: sources/rust/tests/run-make/extern-fn-mangle/test.c

## Purpose
This C fixture belongs to the `extern-fn-mangle` run-make test and supplies the native side of the extern fn mangle scenario for compilation, linking, or ABI interaction with Rust. The file has 8 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <stdint.h>`; `uint32_t foo();`; `uint32_t bar();`

## Important APIs/Data Structures
- include `<stdint.h>`
- C function/prototype `foo`
- C function/prototype `bar`
- C function/prototype `add`
- C function/prototype `foo`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
