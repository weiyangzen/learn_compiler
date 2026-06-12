# Research: sources/rust/tests/run-make/glibc-staticlib-args/library.rs

## Purpose
This Rust crate fixture belongs to the `glibc-staticlib-args` run-make test and supplies Rust code used to exercise the glibc staticlib args behavior under the local rmake script. The file has 4 lines and exports stable symbol names, uses an explicit extern ABI. Initial content cues: `#[no_mangle]`; `pub extern "C" fn args_check() {`; `assert_ne!(std::env::args_os().count(), 0);`

## Important APIs/Data Structures
- function `args_check`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `program.c`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
