# Research: sources/rust/tests/run-make/naked-symbol-visibility/a_rust_dylib.rs

## Purpose

`sources/rust/tests/run-make/naked-symbol-visibility/a_rust_dylib.rs` is a Rust dylib fixture used by the `naked-symbol-visibility` run-make case, a run-make regression test for naked symbol visibility. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(linkage)`, `crate_type = "dylib"`.
- Functions/entry points: `entry`, `private_vanilla`, `private_naked`, `public_vanilla`, `public_naked_nongeneric`, `public_vanilla_generic`, `public_naked_generic`, `vanilla_external_linkage`, `naked_external_linkage`, `vanilla_weak_linkage`, `naked_weak_linkage`, `function_defined_in_global_asm`.
- Data/module items: structs `Test`; enums none declared directly; statics none declared directly; modules none declared directly.
- Key macros: `asm!`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `naked-symbol-visibility`. It exports stable symbol names; uses the C ABI; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
