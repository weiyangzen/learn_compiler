# Research: sources/rust/tests/run-make/cross-lang-lto-pgo-smoketest-clang/main.rs

## Purpose
This Rust binary entry point belongs to the `cross-lang-lto-pgo-smoketest-clang` run-make test and supplies Rust code used to exercise the cross lang lto pgo smoketest clang behavior under the local rmake script. The file has 11 lines and uses an explicit extern ABI. Initial content cues: `#[link(name = "xyz")]`; `extern "C" {`; `fn c_always_inlined() -> u32;`

## Important APIs/Data Structures
- function `c_always_inlined`
- function `c_never_inlined`
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code.

## Dependencies
- crate/item attribute `#[link(name = "xyz")]`
- attribute `#[link(name = "xyz")]`

## Integration Points
Listed sibling integration files: `clib.c`, `cmain.c`, `rmake.rs`, `rustlib.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. cross-language calls depend on matching symbol names, calling conventions, and native object compatibility. profile generation and profile use depend on exact output paths and runtime execution of the instrumented binary. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
