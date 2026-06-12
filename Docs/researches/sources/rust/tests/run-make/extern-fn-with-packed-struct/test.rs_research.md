# Research: sources/rust/tests/run-make/extern-fn-with-packed-struct/test.rs

## Purpose
This Rust binary entry point belongs to the `extern-fn-with-packed-struct` run-make test and supplies Rust code used to exercise the extern fn with packed struct behavior under the local rmake script. The file has 20 lines and uses an explicit extern ABI. Initial content cues: `#[repr(C, packed)]`; `#[derive(Copy, Clone, Debug, PartialEq)]`; `struct Foo {`

## Important APIs/Data Structures
- function `foo`
- function `main`
- struct `Foo`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- crate/item attribute `#[link(name = "test", kind = "static")]`
- attribute `#[link(name = "test", kind = "static")]`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.c`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
