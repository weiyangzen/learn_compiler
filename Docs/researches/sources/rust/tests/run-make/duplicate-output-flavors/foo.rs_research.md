# Research: sources/rust/tests/run-make/duplicate-output-flavors/foo.rs

## Purpose
This Rust crate fixture belongs to the `duplicate-output-flavors` run-make test and supplies Rust code used to exercise the duplicate output flavors behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_type = "rlib"]`

## Important APIs/Data Structures
- No named API/data declarations were detected; this file functions primarily as orchestration, data, or expected-output material.

## Control Flow
No explicit runtime control flow is defined; the file is consumed as a fixture by the test harness.

## Dependencies
- crate/item attribute `#[crate_type = "rlib"]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
