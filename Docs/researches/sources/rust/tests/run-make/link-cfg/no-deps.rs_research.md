# Research: sources/rust/tests/run-make/link-cfg/no-deps.rs

## Purpose
This Rust binary entry point belongs to the `link-cfg` run-make test and supplies Rust code used to exercise the link cfg behavior under the local rmake script. The file has 20 lines and uses an explicit extern ABI. Initial content cues: `#![feature(link_cfg)]`; `#[link(name = "return1", cfg(foo))]`; `#[link(name = "return2", cfg(bar))]`

## Important APIs/Data Structures
- function `my_function`
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- crate/item attribute `#[feature(link_cfg)]`
- crate/item attribute `#[link(name = "return1", cfg(foo))]`
- crate/item attribute `#[link(name = "return2", cfg(bar))]`
- attribute `#[link(name = "return1", cfg(foo))]`
- attribute `#[link(name = "return2", cfg(bar))]`

## Integration Points
Listed sibling integration files: `dep-with-staticlib.rs`, `dep.rs`, `return1.c`, `return2.c`, `return3.c`, `rmake.rs`, `with-deps.rs`, `with-staticlib-deps.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
