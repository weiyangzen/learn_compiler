# Research: sources/rust/tests/run-make/fat-then-thin-lto/main.rs

## Purpose
This Rust binary entry point belongs to the `fat-then-thin-lto` run-make test and supplies Rust code used to exercise the fat then thin lto behavior under the local rmake script. The file has 11 lines and participates in dynamic-library output. Initial content cues: `#![allow(internal_features)]`; `#![feature(no_core, lang_items)]`; `#![no_core]`

## Important APIs/Data Structures
- function `bar`
- extern crate `lib`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[allow(internal_features)]`
- crate/item attribute `#[feature(no_core, lang_items)]`
- crate/item attribute `#[crate_type = "cdylib"]`
- Rust extern crate `lib`
- attribute `#[unsafe(no_mangle)]`

## Integration Points
Listed sibling integration files: `lib.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
