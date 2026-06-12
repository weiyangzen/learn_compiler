# Research: sources/rust/tests/run-make/incr-foreign-head-span/second_crate.rs

## Purpose
This Rust crate fixture belongs to the `incr-foreign-head-span` run-make test and supplies Rust code used to exercise the incr foreign head span behavior under the local rmake script. The file has 8 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate first_crate;`; `use first_crate::OtherTrait;`; `#[cfg(not(second_run))]`

## Important APIs/Data Structures
- trait `Foo`
- trait `Bar`
- extern crate `first_crate`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- Rust `use first_crate::OtherTrait`
- Rust extern crate `first_crate`

## Integration Points
Listed sibling integration files: `first_crate.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
