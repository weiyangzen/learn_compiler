# Research: sources/rust/tests/run-make/longjmp-across-rust/main.rs

## Purpose
This Rust binary entry point belongs to the `longjmp-across-rust` run-make test and supplies Rust code used to exercise the longjmp across rust behavior under the local rmake script. The file has 21 lines and uses an explicit extern ABI. Initial content cues: `#[link(name = "foo", kind = "static")]`; `extern "C" {`; `fn test_start(f: extern "C" fn());`

## Important APIs/Data Structures
- function `test_start`
- function `test_end`
- function `main`
- function `test_middle`
- function `foo`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[link(name = "foo", kind = "static")]`
- attribute `#[link(name = "foo", kind = "static")]`

## Integration Points
Listed sibling integration files: `foo.c`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
