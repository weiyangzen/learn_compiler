# Research: sources/rust/tests/run-make/cross-lang-lto-pgo-smoketest-clang/cmain.c

## Purpose
This C fixture belongs to the `cross-lang-lto-pgo-smoketest-clang` run-make test and supplies the native side of the cross lang lto pgo smoketest clang scenario for compilation, linking, or ABI interaction with Rust. The file has 12 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <stdint.h>`; `uint32_t rust_always_inlined();`; `uint32_t rust_never_inlined();`

## Important APIs/Data Structures
- include `<stdint.h>`
- C function/prototype `rust_always_inlined`
- C function/prototype `rust_never_inlined`
- C function/prototype `main`

## Control Flow
Native execution starts at `main` when this file is linked as the executable entry point.

## Dependencies
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `clib.c`, `main.rs`, `rmake.rs`, `rustlib.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. cross-language calls depend on matching symbol names, calling conventions, and native object compatibility. profile generation and profile use depend on exact output paths and runtime execution of the instrumented binary.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
