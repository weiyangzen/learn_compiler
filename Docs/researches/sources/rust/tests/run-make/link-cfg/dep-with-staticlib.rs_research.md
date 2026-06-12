# Research: sources/rust/tests/run-make/link-cfg/dep-with-staticlib.rs

## Purpose
This Rust crate fixture belongs to the `link-cfg` run-make test and supplies Rust code used to exercise the link cfg behavior under the local rmake script. The file has 8 lines and uses an explicit extern ABI. Initial content cues: `#![feature(link_cfg)]`; `#![crate_type = "rlib"]`; `#[link(name = "return1", cfg(foo))]`

## Important APIs/Data Structures
- function `my_function`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[feature(link_cfg)]`
- crate/item attribute `#[crate_type = "rlib"]`
- crate/item attribute `#[link(name = "return1", cfg(foo))]`
- crate/item attribute `#[link(name = "return3", kind = "static", cfg(bar))]`
- attribute `#[link(name = "return1", cfg(foo))]`
- attribute `#[link(name = "return3", kind = "static", cfg(bar))]`

## Integration Points
Listed sibling integration files: `dep.rs`, `no-deps.rs`, `return1.c`, `return2.c`, `return3.c`, `rmake.rs`, `with-deps.rs`, `with-staticlib-deps.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
