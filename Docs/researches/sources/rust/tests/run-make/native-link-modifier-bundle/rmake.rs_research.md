# Research: sources/rust/tests/run-make/native-link-modifier-bundle/rmake.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-bundle/rmake.rs` is the run-make harness for the `native-link-modifier-bundle` case, a native-library linking modifier test for native link modifier bundle. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `bundled.rs`, `non-bundled.rs`, `cdylib-bundled.rs`, `cdylib-non-bundled.rs`. It exercises crate-type selections `staticlib`, `rlib`, `staticlib`, `rlib`, `cdylib`, `cdylib`. Harness calls observed: `rustc`, `run`, `build_native_static_lib`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums none declared directly; statics `library`, `library`; modules none declared directly.
- Run-make helper imports: `build_native_static_lib`, `dynamic_lib_name`, `is_windows_msvc`, `llvm_nm`, `rust_lib_name`, `rustc`, `static_lib_name`.
- Harness APIs used in flow: `rustc`, `run`, `build_native_static_lib`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `build_native_static_lib`, `dynamic_lib_name`, `is_windows_msvc`, `llvm_nm`, `rust_lib_name`, `rustc`, `static_lib_name`.
- Local same-test siblings include `bundled.rs`, `cdylib-bundled.rs`, `cdylib-non-bundled.rs`, `native-staticlib.c`, `non-bundled.rs`.

## Integration Points

This is the integration driver for `native-link-modifier-bundle`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
