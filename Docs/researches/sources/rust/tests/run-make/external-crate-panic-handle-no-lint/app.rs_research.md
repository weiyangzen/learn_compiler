# Research: sources/rust/tests/run-make/external-crate-panic-handle-no-lint/app.rs

## Purpose
This Rust binary entry point belongs to the `external-crate-panic-handle-no-lint` run-make test and supplies Rust code used to exercise the external crate panic handle no lint behavior under the local rmake script. The file has 7 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "bin"]`; `#![no_main]`; `#![no_std]`

## Important APIs/Data Structures
- extern crate `panic`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "bin"]`
- crate/item attribute `#[no_main]`
- crate/item attribute `#[no_std]`
- crate/item attribute `#[deny(unused_extern_crates)]`
- Rust extern crate `panic`

## Integration Points
Listed sibling integration files: `panic.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
