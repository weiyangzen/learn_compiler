# Research: sources/rust/tests/run-make/lto-avoid-object-duplication/downstream.rs

## Purpose
This Rust crate fixture belongs to the `lto-avoid-object-duplication` run-make test and supplies Rust code used to exercise the lto avoid object duplication behavior under the local rmake script. The file has 6 lines and exports stable symbol names, uses an explicit extern ABI. Initial content cues: `extern crate upstream;`; `#[no_mangle]`; `pub extern "C" fn foo() {`

## Important APIs/Data Structures
- function `foo`
- extern crate `upstream`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- Rust extern crate `upstream`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `rmake.rs`, `upstream.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
