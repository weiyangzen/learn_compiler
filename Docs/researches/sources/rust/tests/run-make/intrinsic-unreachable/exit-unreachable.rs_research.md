# Research: sources/rust/tests/run-make/intrinsic-unreachable/exit-unreachable.rs

## Purpose
This Rust crate fixture belongs to the `intrinsic-unreachable` run-make test and supplies Rust code used to exercise the intrinsic unreachable behavior under the local rmake script. The file has 18 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![feature(core_intrinsics)]`; `#![crate_type = "lib"]`; `use std::arch::asm;`

## Important APIs/Data Structures
- function `exit`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[feature(core_intrinsics)]`
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[allow(unreachable_code)]`
- Rust `use std::arch::asm`
- Rust `use std::intrinsics`

## Integration Points
Listed sibling integration files: `exit-ret.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
