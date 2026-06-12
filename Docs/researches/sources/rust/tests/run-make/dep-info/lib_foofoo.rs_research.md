# Research: sources/rust/tests/run-make/dep-info/lib_foofoo.rs

## Purpose
This Rust crate fixture belongs to the `dep-info` run-make test and supplies Rust code used to exercise the dep info behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#[path = "foo foo.rs"]`; `pub mod foo;`; `pub mod bar;`

## Important APIs/Data Structures
- mod `foo`
- mod `bar`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `bar.rs`, `erroneous.rs`, `foo foo.rs`, `foo.rs`, `lib.rs`, `lib2.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
