# Research: sources/rust/tests/run-make/export/extern-opt/libinterface.rs

## Purpose
This Rust crate fixture belongs to the `extern-opt` run-make test and supplies Rust code used to exercise the extern opt behavior under the local rmake script. The file has 4 lines and uses an explicit extern ABI. Initial content cues: `#![feature(export_stable)]`; `#[export_stable]`; `pub extern "C" fn foo(x: i32) -> i32;`

## Important APIs/Data Structures
- function `foo`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[feature(export_stable)]`

## Integration Points
Listed sibling integration files: `app.rs`, `libr.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
