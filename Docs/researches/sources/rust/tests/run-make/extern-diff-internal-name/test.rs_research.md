# Research: sources/rust/tests/run-make/extern-diff-internal-name/test.rs

## Purpose
This Rust binary entry point belongs to the `extern-diff-internal-name` run-make test and supplies Rust code used to exercise the extern diff internal name behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#[macro_use]`; `extern crate foo;`; `fn main() {}`

## Important APIs/Data Structures
- function `main`
- extern crate `foo`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- Rust extern crate `foo`

## Integration Points
Listed sibling integration files: `lib.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
