# Research: sources/rust/tests/run-make/manual-link/main.rs

## Purpose
This Rust binary entry point belongs to the `manual-link` run-make test and supplies Rust code used to exercise the manual link behavior under the local rmake script. The file has 5 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate foo;`; `fn main() {`; `foo::foo();`

## Important APIs/Data Structures
- function `main`
- extern crate `foo`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- Rust extern crate `foo`

## Integration Points
Listed sibling integration files: `bar.c`, `foo.c`, `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
