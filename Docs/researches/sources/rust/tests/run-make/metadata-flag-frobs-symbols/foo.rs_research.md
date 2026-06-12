# Research: sources/rust/tests/run-make/metadata-flag-frobs-symbols/foo.rs

## Purpose
This Rust crate fixture belongs to the `metadata-flag-frobs-symbols` run-make test and supplies Rust code used to exercise the metadata flag frobs symbols behavior under the local rmake script. The file has 8 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_name = "foo"]`; `#![crate_type = "rlib"]`; `static FOO: usize = 3;`

## Important APIs/Data Structures
- function `foo`
- static `FOO`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_name = "foo"]`
- crate/item attribute `#[crate_type = "rlib"]`

## Integration Points
Listed sibling integration files: `bar.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
