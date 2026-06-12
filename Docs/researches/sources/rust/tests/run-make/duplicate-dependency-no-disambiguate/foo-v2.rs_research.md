# Research: sources/rust/tests/run-make/duplicate-dependency-no-disambiguate/foo-v2.rs

## Purpose
This Rust crate fixture belongs to the `duplicate-dependency-no-disambiguate` run-make test and supplies Rust code used to exercise the duplicate dependency no disambiguate behavior under the local rmake script. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `pub struct Foo;`

## Important APIs/Data Structures
- struct `Foo`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `foo-v1.rs`, `main.rs`, `rmake.rs`, `use-foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
