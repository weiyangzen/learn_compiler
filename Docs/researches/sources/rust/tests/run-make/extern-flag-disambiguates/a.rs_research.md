# Research: sources/rust/tests/run-make/extern-flag-disambiguates/a.rs

## Purpose
This Rust crate fixture belongs to the `extern-flag-disambiguates` run-make test and supplies Rust code used to exercise the extern flag disambiguates behavior under the local rmake script. The file has 8 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_name = "a"]`; `#![crate_type = "rlib"]`; `static FOO: usize = 3;`

## Important APIs/Data Structures
- function `token`
- static `FOO`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_name = "a"]`
- crate/item attribute `#[crate_type = "rlib"]`

## Integration Points
Listed sibling integration files: `b.rs`, `c.rs`, `d.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
