# Research: sources/rust/tests/run-make/cross-lang-lto-riscv-abi/riscv-xlto.rs

## Purpose
This Rust crate fixture belongs to the `cross-lang-lto-riscv-abi` run-make test and supplies Rust code used to exercise the cross lang lto riscv abi behavior under the local rmake script. The file has 13 lines and exports stable symbol names. Initial content cues: `#![allow(internal_features)]`; `#![feature(no_core, lang_items)]`; `#![no_core]`

## Important APIs/Data Structures
- function `hello`
- trait `PointeeSized`
- trait `MetaSized`
- trait `Sized`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[allow(internal_features)]`
- crate/item attribute `#[feature(no_core, lang_items)]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `cstart.c`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. cross-language calls depend on matching symbol names, calling conventions, and native object compatibility.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
