# Research: sources/rust/tests/run-make/ice-dep-cannot-find-dep/b.rs

## Purpose
This Rust crate fixture belongs to the `ice-dep-cannot-find-dep` run-make test and supplies Rust code used to exercise the ice dep cannot find dep behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate a;`

## Important APIs/Data Structures
- extern crate `a`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- Rust extern crate `a`

## Integration Points
Listed sibling integration files: `a.rs`, `c.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
