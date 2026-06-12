# Research: sources/rust/tests/run-make/extern-fn-with-packed-struct/test.c

## Purpose
This C fixture belongs to the `extern-fn-with-packed-struct` run-make test and supplies the native side of the extern fn with packed struct scenario for compilation, linking, or ABI interaction with Rust. The file has 26 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <assert.h>`; `#ifdef _MSC_VER`; `#pragma pack(push,1)`

## Important APIs/Data Structures
- include `<assert.h>`
- C function/prototype `foo`

## Control Flow
The native side uses assertions to turn ABI or value mismatches into process failure.

## Dependencies
- C/C++ include `<assert.h>`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
