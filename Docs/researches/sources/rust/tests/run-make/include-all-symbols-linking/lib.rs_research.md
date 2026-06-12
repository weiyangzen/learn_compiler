# Research: sources/rust/tests/run-make/include-all-symbols-linking/lib.rs

## Purpose
This Rust crate fixture belongs to the `include-all-symbols-linking` run-make test and supplies Rust code used to exercise the include all symbols linking behavior under the local rmake script. The file has 13 lines and exports stable symbol names, uses an explicit extern ABI. Initial content cues: `mod foo {`; `#[cfg_attr(target_os = "linux", link_section = ".rodata.STATIC")]`; `#[cfg_attr(target_vendor = "apple", link_section = "__DATA,STATIC")]`

## Important APIs/Data Structures
- function `bar`
- static `STATIC`
- mod `foo`
- mod `bar`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[cfg_attr(target_os = "linux", link_section = ".rodata.STATIC")]`
- crate/item attribute `#[cfg_attr(target_vendor = "apple", link_section = "__DATA,STATIC")]`
- attribute `#[cfg_attr(target_os = "linux", link_section = ".rodata.STATIC")]`
- attribute `#[cfg_attr(target_vendor = "apple", link_section = "__DATA,STATIC")]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
