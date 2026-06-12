# Research: sources/rust/tests/run-make/export/disambiguator/libr.rs

## Purpose
This Rust crate fixture belongs to the `disambiguator` run-make test and supplies Rust code used to exercise the disambiguator behavior under the local rmake script. The file has 27 lines and uses an explicit extern ABI, participates in dynamic-library output. Initial content cues: `#![feature(export_stable)]`; `#![crate_type = "sdylib"]`; `#[export_stable]`

## Important APIs/Data Structures
- function `foo`
- function `foo`
- struct `S`
- struct `S1`
- struct `S2`
- impl `S<S1>`
- impl `S<S2>`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[feature(export_stable)]`
- crate/item attribute `#[crate_type = "sdylib"]`

## Integration Points
Listed sibling integration files: `app.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
