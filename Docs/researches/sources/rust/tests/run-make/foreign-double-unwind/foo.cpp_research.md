# Research: sources/rust/tests/run-make/foreign-double-unwind/foo.cpp

## Purpose
This C++ fixture belongs to the `foreign-double-unwind` run-make test and supplies the native side of the foreign double unwind scenario for compilation, linking, or ABI interaction with Rust. The file has 33 lines and uses an explicit extern ABI. Initial content cues: `#include <cstdio>`; `#include <exception>`; `void println(const char* s) {`

## Important APIs/Data Structures
- include `<cstdio>`
- include `<exception>`
- C function/prototype `println`
- C function/prototype `throw_cxx_exception`
- C function/prototype `inner_exception`
- C function/prototype `outer_exception`
- C function/prototype `cxx_catch_callback`

## Control Flow
Extern declarations bridge to functions supplied by Rust or by sibling native objects.

## Dependencies
- C/C++ include `<cstdio>`
- C/C++ include `<exception>`

## Integration Points
Listed sibling integration files: `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
