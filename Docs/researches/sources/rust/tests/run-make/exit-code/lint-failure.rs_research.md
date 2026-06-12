# Research: sources/rust/tests/run-make/exit-code/lint-failure.rs

## Purpose
This Rust binary entry point belongs to the `exit-code` run-make test and supplies Rust code used to exercise the exit code behavior under the local rmake script. The file has 6 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![deny(broken_intra_doc_links)]`; `pub fn main() {`; `println!("Hello, world!");`

## Important APIs/Data Structures
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- crate/item attribute `#[deny(broken_intra_doc_links)]`

## Integration Points
Listed sibling integration files: `compile-error.rs`, `rmake.rs`, `success.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
