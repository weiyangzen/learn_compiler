# Research: sources/rust/tests/run-make/mir-opt-bisect-limit/main.rs

## Purpose
This Rust binary entry point belongs to the `mir-opt-bisect-limit` run-make test and supplies Rust code used to exercise the mir opt bisect limit behavior under the local rmake script. The file has 11 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "lib"]`; `#![no_std]`; `#[inline(never)]`

## Important APIs/Data Structures
- function `callee`
- function `caller`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[no_std]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
