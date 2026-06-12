# Research: sources/rust/compiler/rustc_codegen_cranelift/example/mini_core_hello_world.rs

## Purpose

`mini_core_hello_world.rs` is a no-core executable stress test that exercises cg_clif without a sysroot while still running meaningful runtime behavior.

## Important APIs/Data Structures

Important items include custom `assert` macros, `Termination` lang item, `start` lang item, `SomeTrait`, drop types, static mutation, libc calls, `zeroed`, ABI structs, trait objects, boxes, intrinsics, pattern types, and many runtime checks in `main`.

## Control Flow

Startup enters the custom `start`, optionally prints command-line arguments, calls `main`, then `Termination::report` mutates and validates a static. `main` exercises pointers, FFI output, allocation, trait objects, intrinsics, casts, unsized values, drop glue, and ABI calls.

## Dependencies

Dependencies are `mini_core`, nightly no-core features, libc symbols such as `puts` and `printf`, target-specific linkage settings, and cfg `jit` for JIT execution.

## Integration Points

It is used by `NO_SYSROOT_SUITE` both as `jit.mini_core_hello_world` and `aot.mini_core_hello_world`, making it a key smoke test for no-sysroot codegen and execution.

## Risks

Risks include platform FFI differences, no-core lang-item drift, unsafe pointer assumptions, JIT-only cfg differences, panic-abort behavior, and target support for linkage features.

## Test/Build Signals

Signals are successful AOT build/run with arguments and successful JIT execution when JIT is supported; failures isolate early runtime/codegen issues before std is involved.
