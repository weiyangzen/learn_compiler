# Research: sources/rust/tests/run-make/longjmp-across-rust/foo.c

## Purpose
This C fixture belongs to the `longjmp-across-rust` run-make test and supplies the native side of the longjmp across rust scenario for compilation, linking, or ABI interaction with Rust. The file has 18 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <assert.h>`; `#include <setjmp.h>`; `static jmp_buf ENV;`

## Important APIs/Data Structures
- include `<assert.h>`
- include `<setjmp.h>`
- C function/prototype `test_middle`
- C function/prototype `test_start`
- C function/prototype `test_end`

## Control Flow
Extern declarations bridge to functions supplied by Rust or by sibling native objects. The native side uses assertions to turn ABI or value mismatches into process failure.

## Dependencies
- C/C++ include `<assert.h>`
- C/C++ include `<setjmp.h>`

## Integration Points
Listed sibling integration files: `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
