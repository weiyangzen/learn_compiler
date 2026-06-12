# Research: sources/rust/tests/run-make/intrinsic-unreachable/exit-ret.rs

## Purpose
This Rust crate fixture belongs to the `intrinsic-unreachable` run-make test and supplies Rust code used to exercise the intrinsic unreachable behavior under the local rmake script. The file has 15 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "lib"]`; `use std::arch::asm;`; `#[deny(unreachable_code)]`

## Important APIs/Data Structures
- function `exit`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[deny(unreachable_code)]`
- Rust `use std::arch::asm`

## Integration Points
Listed sibling integration files: `exit-unreachable.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
