# Research: sources/rust/tests/run-make/doctests-keep-binaries-2024/t.rs

## Purpose
This Rust crate fixture belongs to the `doctests-keep-binaries-2024` run-make test and supplies Rust code used to exercise the doctests keep binaries 2024 behavior under the local rmake script. The file has 11 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `pub fn foople() {}`; `pub fn florp() {}`

## Important APIs/Data Structures
- function `foople`
- function `florp`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
