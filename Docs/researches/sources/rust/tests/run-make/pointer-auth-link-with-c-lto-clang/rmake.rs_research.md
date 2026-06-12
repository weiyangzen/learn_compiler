# Research: sources/rust/tests/run-make/pointer-auth-link-with-c-lto-clang/rmake.rs

## Purpose

`sources/rust/tests/run-make/pointer-auth-link-with-c-lto-clang/rmake.rs` is the run-make harness for the `pointer-auth-link-with-c-lto-clang` case, a run-make regression test for pointer auth link with c lto clang. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-force-clang-based-tests`, `//@ only-aarch64`, `//@ ignore-apple`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `test.c`, `test.rs`, `test.bin`. Notable rustc/linker flags include `-v`, `-mbranch-protection=bti+gcs+pac-ret+b-key+leaf`, `-c`, `-Cunsafe-allow-abi-mismatch=branch-protection`, `-Zbranch-protection=bti,gcs,pac-ret,leaf`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums none declared directly; statics `PAUTH_A_KEY_PATTERN`, `str`, `PAUTH_B_KEY_PATTERN`, `str`; modules none declared directly.
- Run-make helper imports: `clang`, `env_var`, `llvm_ar`, `llvm_objdump`, `run`, `rustc`, `static_lib_name`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `clang`, `env_var`, `llvm_ar`, `llvm_objdump`, `run`, `rustc`, `static_lib_name`.
- Local same-test siblings include `test.c`, `test.rs`.

## Integration Points

This is the integration driver for `pointer-auth-link-with-c-lto-clang`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
