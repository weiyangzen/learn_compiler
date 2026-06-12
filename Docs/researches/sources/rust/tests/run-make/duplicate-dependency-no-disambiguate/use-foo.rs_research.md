# Research: sources/rust/tests/run-make/duplicate-dependency-no-disambiguate/use-foo.rs

## Purpose
This Rust crate fixture belongs to the `duplicate-dependency-no-disambiguate` run-make test and supplies Rust code used to exercise the duplicate dependency no disambiguate behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use foo as _;`

## Important APIs/Data Structures
- No named API/data declarations were detected; this file functions primarily as orchestration, data, or expected-output material.

## Control Flow
No explicit runtime control flow is defined; the file is consumed as a fixture by the test harness.

## Dependencies
- Rust `use foo as _`

## Integration Points
Listed sibling integration files: `foo-v1.rs`, `foo-v2.rs`, `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
