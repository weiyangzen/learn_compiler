# Research: sources/rust/tests/run-make/linkage-attr-on-static/bar.rs

## Purpose
This Rust binary entry point belongs to the `linkage-attr-on-static` run-make test and supplies Rust code used to exercise the linkage attr on static behavior under the local rmake script. The file has 16 lines and exports stable symbol names, uses an explicit extern ABI. Initial content cues: `#![feature(linkage)]`; `#[no_mangle]`; `#[linkage = "external"]`

## Important APIs/Data Structures
- function `what`
- function `main`
- static `BAZ`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- crate/item attribute `#[feature(linkage)]`
- crate/item attribute `#[linkage = "external"]`
- crate/item attribute `#[link(name = "foo", kind = "static")]`
- attribute `#[no_mangle]`
- attribute `#[linkage = "external"]`
- attribute `#[link(name = "foo", kind = "static")]`

## Integration Points
Listed sibling integration files: `foo.c`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
