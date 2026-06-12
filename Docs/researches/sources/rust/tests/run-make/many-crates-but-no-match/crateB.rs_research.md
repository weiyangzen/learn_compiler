# Research: sources/rust/tests/run-make/many-crates-but-no-match/crateB.rs

## Purpose
This Rust crate fixture belongs to the `many-crates-but-no-match` run-make test and supplies Rust code used to exercise the many crates but no match behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate crateA;`

## Important APIs/Data Structures
- extern crate `crateA`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- Rust extern crate `crateA`

## Integration Points
Listed sibling integration files: `crateA1.rs`, `crateA2.rs`, `crateA3.rs`, `crateC.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
