# Research: sources/rust/tests/run-make/link-native-static-lib-to-dylib/foo.rs

## Purpose
This Rust crate fixture belongs to the `link-native-static-lib-to-dylib` run-make test and supplies Rust code used to exercise the link native static lib to dylib behavior under the local rmake script. The file has 6 lines and uses an explicit extern ABI, participates in dynamic-library output. Initial content cues: `#![crate_type = "dylib"]`; `#[link(name = "foo", kind = "static")]`; `extern "C" {`

## Important APIs/Data Structures
- function `foo`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "dylib"]`
- crate/item attribute `#[link(name = "foo", kind = "static")]`
- attribute `#[link(name = "foo", kind = "static")]`

## Integration Points
Listed sibling integration files: `bar.rs`, `foo.c`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
