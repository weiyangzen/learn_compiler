# Research: sources/rust/tests/run-make/extern-multiple-copies2/foo2.rs

## Purpose
This Rust crate fixture belongs to the `extern-multiple-copies2` run-make test and supplies Rust code used to exercise the extern multiple copies2 behavior under the local rmake script. The file has 8 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "rlib"]`; `#[macro_use]`; `extern crate foo1;`

## Important APIs/Data Structures
- function `foo2`
- extern crate `foo1`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "rlib"]`
- Rust extern crate `foo1`

## Integration Points
Listed sibling integration files: `bar.rs`, `foo1.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
