# Research: sources/rust/tests/run-make/extern-fn-explicit-align/test.c

## Purpose
This C fixture belongs to the `extern-fn-explicit-align` run-make test and supplies the native side of the extern fn explicit align scenario for compilation, linking, or ABI interaction with Rust. The file has 93 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <assert.h>`; `#include <stdbool.h>`; `#include <stdint.h>`

## Important APIs/Data Structures
- include `<assert.h>`
- include `<stdbool.h>`
- include `<stdint.h>`
- include `<string.h>`
- C function/prototype `many_args`

## Control Flow
The native side uses assertions to turn ABI or value mismatches into process failure.

## Dependencies
- C/C++ include `<assert.h>`
- C/C++ include `<stdbool.h>`
- C/C++ include `<stdint.h>`
- C/C++ include `<string.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
