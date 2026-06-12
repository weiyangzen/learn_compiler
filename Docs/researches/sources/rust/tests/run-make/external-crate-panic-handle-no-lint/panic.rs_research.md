# Research: sources/rust/tests/run-make/external-crate-panic-handle-no-lint/panic.rs

## Purpose
This Rust crate fixture belongs to the `external-crate-panic-handle-no-lint` run-make test and supplies Rust code used to exercise the external crate panic handle no lint behavior under the local rmake script. The file has 10 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "lib"]`; `#![feature(panic_handler)]`; `#![no_std]`

## Important APIs/Data Structures
- function `panic`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[feature(panic_handler)]`
- crate/item attribute `#[no_std]`
- Rust `use core::panic::PanicInfo`

## Integration Points
Listed sibling integration files: `app.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
