# Research: sources/rust/tests/run-make/doctests-merge/doctest-standalone.rs

## Purpose
This Rust crate fixture belongs to the `doctests-merge` run-make test and supplies Rust code used to exercise the doctests merge behavior under the local rmake script. The file has 18 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![crate_name = "foo"]`; `#![crate_type = "lib"]`; `pub fn init() {`

## Important APIs/Data Structures
- function `init`
- static `mut`

## Control Flow
Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- crate/item attribute `#[crate_name = "foo"]`
- crate/item attribute `#[crate_type = "lib"]`

## Integration Points
Listed sibling integration files: `doctest.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
