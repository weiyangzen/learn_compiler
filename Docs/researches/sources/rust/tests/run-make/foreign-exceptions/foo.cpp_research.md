# Research: sources/rust/tests/run-make/foreign-exceptions/foo.cpp

## Purpose
This C++ fixture belongs to the `foreign-exceptions` run-make test and supplies the native side of the foreign exceptions scenario for compilation, linking, or ABI interaction with Rust. The file has 60 lines and uses an explicit extern ABI. Initial content cues: `#include <assert.h>`; `#include <stddef.h>`; `#include <stdio.h>`

## Important APIs/Data Structures
- include `<assert.h>`
- include `<stddef.h>`
- include `<stdio.h>`
- C function/prototype `println`
- C function/prototype `rust_catch_callback`
- C function/prototype `throw_cxx_exception`
- C function/prototype `exception`
- C function/prototype `test_cxx_exception`
- C function/prototype `cxx_catch_callback`

## Control Flow
Extern declarations bridge to functions supplied by Rust or by sibling native objects. The native side uses assertions to turn ABI or value mismatches into process failure.

## Dependencies
- C/C++ include `<assert.h>`
- C/C++ include `<stddef.h>`
- C/C++ include `<stdio.h>`

## Integration Points
Listed sibling integration files: `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
