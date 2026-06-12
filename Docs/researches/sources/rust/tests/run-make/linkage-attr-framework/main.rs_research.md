# Research: sources/rust/tests/run-make/linkage-attr-framework/main.rs

## Purpose
This Rust binary entry point belongs to the `linkage-attr-framework` run-make test and supplies Rust code used to exercise the linkage attr framework behavior under the local rmake script. The file has 17 lines and uses an explicit extern ABI. Initial content cues: `#![cfg_attr(any(weak, both), feature(link_arg_attribute))]`; `#[cfg_attr(any(link, both), link(name = "CoreFoundation", kind = "framework"))]`; `#[cfg_attr(`

## Important APIs/Data Structures
- function `CFRunLoopGetTypeID`
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[cfg_attr(any(weak, both), feature(link_arg_attribute))]`
- crate/item attribute `#[cfg_attr(any(link, both), link(name = "CoreFoundation", kind = "framework"))]`
- crate/item attribute `#[cfg_attr( any(weak, both), link(name = "-weak_framework", kind = "link-arg", modifiers = "+verbatim"), link(name = "C...]`
- attribute `#[cfg_attr(any(link, both), link(name = "CoreFoundation", kind = "framework"))]`
- attribute `#[cfg_attr( any(weak, both), link(name = "-weak_framework", kind = "link-arg", modifiers = "+verbat...]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
