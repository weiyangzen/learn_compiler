# Research: sources/rust/tests/run-make/lto-avoid-object-duplication/upstream.rs

## Purpose
This Rust crate fixture belongs to the `lto-avoid-object-duplication` run-make test and supplies Rust code used to exercise the lto avoid object duplication behavior under the local rmake script. The file has 6 lines and exports stable symbol names, uses an explicit extern ABI, participates in static-library output. Initial content cues: `#[no_mangle]`; `pub extern "C" fn issue64153_test_function(x: u32) -> u32 {`; `x + 1`

## Important APIs/Data Structures
- function `issue64153_test_function`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `downstream.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
