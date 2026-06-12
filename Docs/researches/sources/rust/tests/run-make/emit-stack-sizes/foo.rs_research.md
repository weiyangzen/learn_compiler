# Research: sources/rust/tests/run-make/emit-stack-sizes/foo.rs

## Purpose
This Rust crate fixture belongs to the `emit-stack-sizes` run-make test and supplies Rust code used to exercise the emit stack sizes behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "lib"]`; `#[inline(never)]`; `pub fn foo() {}`

## Important APIs/Data Structures
- function `foo`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
