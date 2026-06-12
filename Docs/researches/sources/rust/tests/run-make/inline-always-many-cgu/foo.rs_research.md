# Research: sources/rust/tests/run-make/inline-always-many-cgu/foo.rs

## Purpose
This Rust crate fixture belongs to the `inline-always-many-cgu` run-make test and supplies Rust code used to exercise the inline always many cgu behavior under the local rmake script. The file has 13 lines and exports stable symbol names. Initial content cues: `#![crate_type = "lib"]`; `pub mod a {`; `#[inline(always)]`

## Important APIs/Data Structures
- function `foo`
- function `bar`
- function `bar`
- mod `a`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
