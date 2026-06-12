# Research: sources/rust/tests/run-make/extern-multiple-copies/bar.rs

## Purpose
This Rust binary entry point belongs to the `extern-multiple-copies` run-make test and supplies Rust code used to exercise the extern multiple copies behavior under the local rmake script. The file has 6 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate foo1;`; `extern crate foo2; // foo2 first to exhibit the bug`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- extern crate `foo1`
- extern crate `foo2`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- Rust extern crate `foo1`
- Rust extern crate `foo2`

## Integration Points
Listed sibling integration files: `foo1.rs`, `foo2.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
