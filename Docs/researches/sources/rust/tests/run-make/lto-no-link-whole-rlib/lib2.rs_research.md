# Research: sources/rust/tests/run-make/lto-no-link-whole-rlib/lib2.rs

## Purpose
This Rust crate fixture belongs to the `lto-no-link-whole-rlib` run-make test and supplies Rust code used to exercise the lto no link whole rlib behavior under the local rmake script. The file has 12 lines and uses an explicit extern ABI. Initial content cues: `#![crate_type = "rlib"]`; `extern crate lib1;`; `#[link(name = "bar", kind = "static")]`

## Important APIs/Data Structures
- function `foo`
- function `foo2`
- extern crate `lib1`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "rlib"]`
- crate/item attribute `#[link(name = "bar", kind = "static")]`
- Rust extern crate `lib1`
- attribute `#[link(name = "bar", kind = "static")]`

## Integration Points
Listed sibling integration files: `bar.c`, `foo.c`, `lib1.rs`, `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
