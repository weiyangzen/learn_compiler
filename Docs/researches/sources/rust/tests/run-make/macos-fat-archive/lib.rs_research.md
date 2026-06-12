# Research: sources/rust/tests/run-make/macos-fat-archive/lib.rs

## Purpose
This Rust crate fixture belongs to the `macos-fat-archive` run-make test and supplies Rust code used to exercise the macos fat archive behavior under the local rmake script. The file has 3 lines and uses an explicit extern ABI. Initial content cues: `extern "C" {`; `pub fn native_func();`; `}`

## Important APIs/Data Structures
- function `native_func`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `native-library.c`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
