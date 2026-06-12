# Research: sources/rust/tests/run-make/mismatching-target-triples/bar.rs

## Purpose
This Rust crate fixture belongs to the `mismatching-target-triples` run-make test and supplies Rust code used to exercise the mismatching target triples behavior under the local rmake script. The file has 3 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![feature(no_core)]`; `#![no_core]`; `extern crate foo;`

## Important APIs/Data Structures
- extern crate `foo`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[feature(no_core)]`
- Rust extern crate `foo`

## Integration Points
Listed sibling integration files: `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
