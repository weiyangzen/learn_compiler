# Research: sources/rust/tests/run-make/metadata-only-crate-no-ice/foo.rs

## Purpose
This Rust crate fixture belongs to the `metadata-only-crate-no-ice` run-make test and supplies Rust code used to exercise the metadata only crate no ice behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "lib"]`; `extern crate bar;`; `extern crate baz;`

## Important APIs/Data Structures
- extern crate `bar`
- extern crate `baz`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- Rust extern crate `bar`
- Rust extern crate `baz`

## Integration Points
Listed sibling integration files: `bar.rs`, `baz.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
