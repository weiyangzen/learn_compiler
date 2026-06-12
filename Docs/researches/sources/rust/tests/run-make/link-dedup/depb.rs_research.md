# Research: sources/rust/tests/run-make/link-dedup/depb.rs

## Purpose
This Rust crate fixture belongs to the `link-dedup` run-make test and supplies Rust code used to exercise the link dedup behavior under the local rmake script. The file has 8 lines and uses an explicit extern ABI. Initial content cues: `#![feature(link_cfg)]`; `#![crate_type = "rlib"]`; `#[link(name = "testb", cfg(foo))]`

## Important APIs/Data Structures
- No named API/data declarations were detected; this file functions primarily as orchestration, data, or expected-output material.

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[feature(link_cfg)]`
- crate/item attribute `#[crate_type = "rlib"]`
- crate/item attribute `#[link(name = "testb", cfg(foo))]`
- crate/item attribute `#[link(name = "testb", cfg(bar))]`
- attribute `#[link(name = "testb", cfg(foo))]`
- attribute `#[link(name = "testb", cfg(bar))]`

## Integration Points
Listed sibling integration files: `depa.rs`, `depc.rs`, `empty.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
