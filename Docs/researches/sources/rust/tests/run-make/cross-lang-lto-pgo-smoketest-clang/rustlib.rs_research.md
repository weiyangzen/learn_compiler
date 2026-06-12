# Research: sources/rust/tests/run-make/cross-lang-lto-pgo-smoketest-clang/rustlib.rs

## Purpose
This Rust crate fixture belongs to the `cross-lang-lto-pgo-smoketest-clang` run-make test and supplies Rust code used to exercise the cross lang lto pgo smoketest clang behavior under the local rmake script. The file has 12 lines and exports stable symbol names, uses an explicit extern ABI, participates in static-library output. Initial content cues: `#![crate_type = "staticlib"]`; `#[no_mangle]`; `pub extern "C" fn rust_always_inlined() -> u32 {`

## Important APIs/Data Structures
- function `rust_always_inlined`
- function `rust_never_inlined`

## Control Flow
Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[crate_type = "staticlib"]`
- attribute `#[no_mangle]`
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `clib.c`, `cmain.c`, `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. cross-language calls depend on matching symbol names, calling conventions, and native object compatibility. profile generation and profile use depend on exact output paths and runtime execution of the instrumented binary. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
