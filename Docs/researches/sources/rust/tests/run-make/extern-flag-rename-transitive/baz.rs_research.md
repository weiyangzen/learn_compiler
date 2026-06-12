# Research: sources/rust/tests/run-make/extern-flag-rename-transitive/baz.rs

## Purpose
This Rust crate fixture belongs to the `extern-flag-rename-transitive` run-make test and supplies Rust code used to exercise the extern flag rename transitive behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "rlib"]`; `extern crate a;`; `extern crate bar;`

## Important APIs/Data Structures
- extern crate `a`
- extern crate `bar`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "rlib"]`
- Rust extern crate `a`
- Rust extern crate `bar`

## Integration Points
Listed sibling integration files: `bar.rs`, `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
