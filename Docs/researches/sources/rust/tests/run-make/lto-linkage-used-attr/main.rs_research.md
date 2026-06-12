# Research: sources/rust/tests/run-make/lto-linkage-used-attr/main.rs

## Purpose
This Rust binary entry point belongs to the `lto-linkage-used-attr` run-make test and supplies Rust code used to exercise the lto linkage used attr behavior under the local rmake script. The file has 10 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate lib;`; `use lib::trampolines::*;`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- extern crate `lib`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- Rust `use lib::trampolines::*`
- Rust extern crate `lib`

## Integration Points
Listed sibling integration files: `lib.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
