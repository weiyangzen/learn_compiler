# Research: sources/rust/tests/run-make/extern-flag-disambiguates/c.rs

## Purpose
This Rust crate fixture belongs to the `extern-flag-disambiguates` run-make test and supplies Rust code used to exercise the extern flag disambiguates behavior under the local rmake script. The file has 13 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_name = "c"]`; `#![crate_type = "rlib"]`; `extern crate a;`

## Important APIs/Data Structures
- function `token`
- function `a_token`
- static `FOO`
- extern crate `a`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_name = "c"]`
- crate/item attribute `#[crate_type = "rlib"]`
- Rust extern crate `a`

## Integration Points
Listed sibling integration files: `a.rs`, `b.rs`, `d.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
