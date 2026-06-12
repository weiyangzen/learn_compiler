# Research: sources/rust/tests/run-make/link-cfg/with-staticlib-deps.rs

## Purpose
This Rust binary entry point belongs to the `link-cfg` run-make test and supplies Rust code used to exercise the link cfg behavior under the local rmake script. The file has 14 lines and participates in static-library output. Initial content cues: `extern crate dep_with_staticlib;`; `fn main() {`; `unsafe {`

## Important APIs/Data Structures
- function `main`
- extern crate `dep_with_staticlib`

## Control Flow
When compiled as a binary, execution starts at `main`. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- Rust extern crate `dep_with_staticlib`

## Integration Points
Listed sibling integration files: `dep-with-staticlib.rs`, `dep.rs`, `no-deps.rs`, `return1.c`, `return2.c`, `return3.c`, `rmake.rs`, `with-deps.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
