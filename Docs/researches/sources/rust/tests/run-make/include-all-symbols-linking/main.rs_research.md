# Research: sources/rust/tests/run-make/include-all-symbols-linking/main.rs

## Purpose
This Rust binary entry point belongs to the `include-all-symbols-linking` run-make test and supplies Rust code used to exercise the include all symbols linking behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate lib;`

## Important APIs/Data Structures
- extern crate `lib`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- Rust extern crate `lib`

## Integration Points
Listed sibling integration files: `lib.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
