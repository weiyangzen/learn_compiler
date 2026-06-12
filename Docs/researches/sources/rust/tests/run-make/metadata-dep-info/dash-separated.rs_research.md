# Research: sources/rust/tests/run-make/metadata-dep-info/dash-separated.rs

## Purpose
This Rust crate fixture belongs to the `metadata-dep-info` run-make test and supplies Rust code used to exercise the metadata dep info behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `pub struct Foo;`

## Important APIs/Data Structures
- struct `Foo`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
