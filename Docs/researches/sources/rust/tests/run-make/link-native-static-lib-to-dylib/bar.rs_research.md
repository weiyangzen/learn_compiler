# Research: sources/rust/tests/run-make/link-native-static-lib-to-dylib/bar.rs

## Purpose
This Rust binary entry point belongs to the `link-native-static-lib-to-dylib` run-make test and supplies Rust code used to exercise the link native static lib to dylib behavior under the local rmake script. The file has 4 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate foo;`; `fn main() {`; `unsafe { foo::foo() }`

## Important APIs/Data Structures
- function `main`
- extern crate `foo`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- Rust extern crate `foo`

## Integration Points
Listed sibling integration files: `foo.c`, `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
