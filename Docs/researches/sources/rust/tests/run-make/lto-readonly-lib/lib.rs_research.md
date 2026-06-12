# Research: sources/rust/tests/run-make/lto-readonly-lib/lib.rs

## Purpose
This Rust crate fixture belongs to the `lto-readonly-lib` run-make test and supplies Rust code used to exercise the lto readonly lib behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "rlib"]`

## Important APIs/Data Structures
- No named API/data declarations were detected; this file functions primarily as orchestration, data, or expected-output material.

## Control Flow
No explicit runtime control flow is defined; the file is consumed as a fixture by the test harness.

## Dependencies
- crate/item attribute `#[crate_type = "rlib"]`

## Integration Points
Listed sibling integration files: `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
