# Research: sources/rust/tests/run-make/mingw-export-call-convention/foo.rs

## Purpose
This Rust crate fixture belongs to the `mingw-export-call-convention` run-make test and supplies Rust code used to exercise the mingw export call convention behavior under the local rmake script. The file has 4 lines and exports stable symbol names, uses an explicit extern ABI, participates in dynamic-library output. Initial content cues: `#![crate_type = "cdylib"]`; `#[no_mangle]`; `pub extern "system" fn bar() {}`

## Important APIs/Data Structures
- function `bar`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "cdylib"]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
