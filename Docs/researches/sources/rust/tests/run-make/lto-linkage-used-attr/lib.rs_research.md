# Research: sources/rust/tests/run-make/lto-linkage-used-attr/lib.rs

## Purpose
This Rust crate fixture belongs to the `lto-linkage-used-attr` run-make test and supplies Rust code used to exercise the lto linkage used attr behavior under the local rmake script. The file has 50 lines and uses an explicit extern ABI, participates in dynamic-library output. Initial content cues: `#![crate_type = "rlib"]`; `#![crate_type = "cdylib"]`; `#[macro_export]`

## Important APIs/Data Structures
- function `table_fill_funcref`
- function `table_fill_externref`
- function `impl_table_fill_funcref`
- function `impl_table_fill_externref`
- mod `trampolines`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "rlib"]`
- crate/item attribute `#[crate_type = "cdylib"]`

## Integration Points
Listed sibling integration files: `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
