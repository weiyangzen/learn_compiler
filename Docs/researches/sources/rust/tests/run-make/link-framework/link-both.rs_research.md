# Research: sources/rust/tests/run-make/link-framework/link-both.rs

## Purpose
This Rust binary entry point belongs to the `link-framework` run-make test and supplies Rust code used to exercise the link framework behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate dep_link_framework;`; `extern crate dep_link_weak_framework;`; `fn main() {}`

## Important APIs/Data Structures
- function `main`
- extern crate `dep_link_framework`
- extern crate `dep_link_weak_framework`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- Rust extern crate `dep_link_framework`
- Rust extern crate `dep_link_weak_framework`

## Integration Points
Listed sibling integration files: `dep-link-framework.rs`, `dep-link-weak-framework.rs`, `empty.rs`, `link-framework.rs`, `link-weak-framework.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
