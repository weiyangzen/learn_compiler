# Research: sources/rust/tests/run-make/linker-warning/main.rs

## Purpose
This Rust binary entry point belongs to the `linker-warning` run-make test and supplies Rust code used to exercise the linker warning behavior under the local rmake script. The file has 10 lines and uses an explicit extern ABI. Initial content cues: `unsafe extern "C" {`; `#[cfg(only_foo)]`; `fn does_not_exist(p: *const u8) -> *const foo::Foo;`

## Important APIs/Data Structures
- function `does_not_exist`
- function `does_not_exist`
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `bar.rs`, `deny-linker-lint.txt`, `deny-warnings.txt`, `fake-linker.rs`, `foo.rs`, `rmake.rs`, `short-error.txt`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
