# Research: sources/rust/tests/run-make/min-global-align/min_global_align.rs

## Purpose
This Rust crate fixture belongs to the `min-global-align` run-make test and supplies Rust code used to exercise the min global align behavior under the local rmake script. The file has 38 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![feature(no_core, lang_items, freeze_impls)]`; `#![crate_type = "rlib"]`; `#![no_core]`

## Important APIs/Data Structures
- function `drop_glue`
- trait `PointeeSized`
- trait `MetaSized`
- trait `Sized`
- trait `Copy`
- trait `Freeze`
- trait `Sync`
- const `CONST_BOOL`
- static `STATIC_BOOL`
- static `mut`
- static `CONST_BOOL_REF`
- impl `Copy for bool`
- impl `Copy for &bool`
- impl `Freeze for T`
- impl `Sync for bool`
- impl `Sync for &'static bool`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[feature(no_core, lang_items, freeze_impls)]`
- crate/item attribute `#[crate_type = "rlib"]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
