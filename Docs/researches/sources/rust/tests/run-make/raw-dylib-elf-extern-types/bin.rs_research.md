# Research: sources/rust/tests/run-make/raw-dylib-elf-extern-types/bin.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-elf-extern-types/bin.rs` is a Rust executable fixture used by the `raw-dylib-elf-extern-types` run-make case, a raw-dylib import/linking test for raw dylib elf extern types. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(extern_types)`, `feature(raw_dylib_elf)`.
- Functions/entry points: `create_foo`, `get_foo`, `set_foo`, `main`.
- Native link attributes: `name = "extern", kind = "raw-dylib"`.
- Key macros: `println!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Native libraries requested through `#[link]`: `name = "extern", kind = "raw-dylib"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `extern.c`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-elf-extern-types`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
