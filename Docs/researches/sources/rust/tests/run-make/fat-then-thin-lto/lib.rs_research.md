# Research: sources/rust/tests/run-make/fat-then-thin-lto/lib.rs

## Purpose
This Rust crate fixture belongs to the `fat-then-thin-lto` run-make test and supplies Rust code used to exercise the fat then thin lto behavior under the local rmake script. The file has 13 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![allow(internal_features)]`; `#![feature(no_core, lang_items)]`; `#![no_core]`

## Important APIs/Data Structures
- function `foo`
- trait `PointeeSized`
- trait `MetaSized`
- trait `Sized`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[allow(internal_features)]`
- crate/item attribute `#[feature(no_core, lang_items)]`
- crate/item attribute `#[crate_type = "rlib"]`

## Integration Points
Listed sibling integration files: `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
