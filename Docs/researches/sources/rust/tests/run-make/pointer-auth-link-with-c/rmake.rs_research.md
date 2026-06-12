# Research: sources/rust/tests/run-make/pointer-auth-link-with-c/rmake.rs

## Purpose

`sources/rust/tests/run-make/pointer-auth-link-with-c/rmake.rs` is the run-make harness for the `pointer-auth-link-with-c` case, a run-make regression test for pointer auth link with c. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-aarch64`, `//@ ignore-apple`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `test.rs`, `test.c`, `test.rs`, `test.c`, `test.rs`. Notable rustc/linker flags include `-Cunsafe-allow-abi-mismatch=branch-protection`, `-Zbranch-protection=bti,gcs,pac-ret,leaf`, `-v`, `-c`, `-mbranch-protection=bti+gcs+pac-ret+leaf`, `-Cunsafe-allow-abi-mismatch=branch-protection`, `-Zbranch-protection=bti,gcs,pac-ret,leaf`, `-v`, `-c`, `-mbranch-protection=bti+pac-ret+pc+leaf`, `-Cunsafe-allow-abi-mismatch=branch-protection`, `-Zbranch-protection=bti,pac-ret,pc,leaf`. Harness calls observed: `rustc`, `cc`, `run`, `build_native_static_lib`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `build_native_static_lib`, `cc`, `is_windows_msvc`, `llvm_ar`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `cc`, `run`, `build_native_static_lib`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `build_native_static_lib`, `cc`, `is_windows_msvc`, `llvm_ar`, `run`, `rustc`.
- Local same-test siblings include `test.c`, `test.rs`.

## Integration Points

This is the integration driver for `pointer-auth-link-with-c`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
