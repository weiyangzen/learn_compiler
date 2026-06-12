# Research: sources/rust/tests/run-make/extern-fn-with-union/testcrate.rs

## Purpose
This Rust crate fixture belongs to the `extern-fn-with-union` run-make test and supplies Rust code used to exercise the extern fn with union behavior under the local rmake script. The file has 11 lines and uses an explicit extern ABI. Initial content cues: `#![crate_type = "lib"]`; `#[repr(C)]`; `pub struct TestUnion {`

## Important APIs/Data Structures
- function `give_back`
- struct `TestUnion`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[link(name = "ctest", kind = "static")]`
- attribute `#[link(name = "ctest", kind = "static")]`

## Integration Points
Listed sibling integration files: `ctest.c`, `rmake.rs`, `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
