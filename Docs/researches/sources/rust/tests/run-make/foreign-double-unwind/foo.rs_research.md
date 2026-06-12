# Research: sources/rust/tests/run-make/foreign-double-unwind/foo.rs

## Purpose
This Rust binary entry point belongs to the `foreign-double-unwind` run-make test and supplies Rust code used to exercise the foreign double unwind behavior under the local rmake script. The file has 24 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern "C-unwind" {`; `fn throw_cxx_exception();`; `fn cxx_catch_callback(cb: extern "C-unwind" fn());`

## Important APIs/Data Structures
- function `throw_cxx_exception`
- function `cxx_catch_callback`
- function `drop`
- function `test_double_unwind`
- function `main`
- struct `ThrowOnDrop`
- impl `Drop for ThrowOnDrop`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `foo.cpp`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
