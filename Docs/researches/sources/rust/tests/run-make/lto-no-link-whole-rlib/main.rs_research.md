# Research: sources/rust/tests/run-make/lto-no-link-whole-rlib/main.rs

## Purpose
This Rust binary entry point belongs to the `lto-no-link-whole-rlib` run-make test and supplies Rust code used to exercise the lto no link whole rlib behavior under the local rmake script. The file has 7 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate lib1;`; `extern crate lib2;`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- extern crate `lib1`
- extern crate `lib2`

## Control Flow
When compiled as a binary, execution starts at `main`. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- Rust extern crate `lib1`
- Rust extern crate `lib2`

## Integration Points
Listed sibling integration files: `bar.c`, `foo.c`, `lib1.rs`, `lib2.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
