# Research: sources/rust/tests/run-make/no-alloc-shim/foo.rs

## Purpose

`sources/rust/tests/run-make/no-alloc-shim/foo.rs` is a Rust executable fixture used by the `no-alloc-shim` run-make case, a negative or edge-case compiler behavior test for no alloc shim. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(rustc_attrs)`, `no_std`, `no_main`.
- External crate edges: `alloc`.
- Functions/entry points: `panic_handler`, `rust_eh_personality`, `alloc`, `dealloc`, `__rust_no_alloc_shim_is_unstable_v2`, `main`.
- Data/module items: structs `Alloc`; enums none declared directly; statics `ALLOC`; modules none declared directly.
- Key macros: `assert_eq!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `alloc`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-alloc-shim`. It imports `alloc`; exports stable symbol names; uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
