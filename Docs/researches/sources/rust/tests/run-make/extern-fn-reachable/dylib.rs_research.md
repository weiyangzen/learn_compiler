# Research: sources/rust/tests/run-make/extern-fn-reachable/dylib.rs

## Purpose
This Rust crate fixture belongs to the `extern-fn-reachable` run-make test and supplies Rust code used to exercise the extern fn reachable behavior under the local rmake script. The file has 34 lines and exports stable symbol names, uses an explicit extern ABI, participates in dynamic-library output. Initial content cues: `#![crate_type = "dylib"]`; `#![allow(dead_code)]`; `#[no_mangle]`

## Important APIs/Data Structures
- function `fun1`
- function `fun2`
- function `fun3`
- function `fun4`
- function `fun5`
- function `fun6`
- mod `foo`
- mod `bar`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "dylib"]`
- crate/item attribute `#[allow(dead_code)]`
- attribute `#[no_mangle]`
- attribute `#[no_mangle]`
- attribute `#[no_mangle]`
- attribute `#[no_mangle]`
- attribute `#[no_mangle]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
