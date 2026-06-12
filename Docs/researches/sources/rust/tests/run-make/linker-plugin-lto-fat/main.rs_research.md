# Research: sources/rust/tests/run-make/linker-plugin-lto-fat/main.rs

## Purpose
This Rust binary entry point belongs to the `linker-plugin-lto-fat` run-make test and supplies Rust code used to exercise the linker plugin lto fat behavior under the local rmake script. The file has 22 lines and exports stable symbol names, uses an explicit extern ABI, participates in dynamic-library output. Initial content cues: `#![allow(internal_features)]`; `#![feature(no_core, lang_items)]`; `#![no_core]`

## Important APIs/Data Structures
- function `ir_callee`
- function `rs_foo`
- trait `PointeeSized`
- trait `MetaSized`
- trait `Sized`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[allow(internal_features)]`
- crate/item attribute `#[feature(no_core, lang_items)]`
- crate/item attribute `#[crate_type = "cdylib"]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `ir.ll`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
