# Research: sources/rust/tests/run-make/macos-deployment-target-warning/main.rs

## Purpose
This Rust binary entry point belongs to the `macos-deployment-target-warning` run-make test and supplies Rust code used to exercise the macos deployment target warning behavior under the local rmake script. The file has 8 lines and uses an explicit extern ABI. Initial content cues: `#![warn(linker_info, linker_messages)]`; `unsafe extern "C" {`; `safe fn foo();`

## Important APIs/Data Structures
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[warn(linker_info, linker_messages)]`

## Integration Points
Listed sibling integration files: `foo.c`, `rmake.rs`, `warnings.txt`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
