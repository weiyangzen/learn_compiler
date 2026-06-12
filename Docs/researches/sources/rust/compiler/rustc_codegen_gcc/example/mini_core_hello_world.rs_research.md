# Research: sources/rust/compiler/rustc_codegen_gcc/example/mini_core_hello_world.rs

## Purpose

`mini_core_hello_world.rs` is a no-core executable stress test built on `mini_core`. It validates startup, C interop, formatting-free output, allocation, trait objects, intrinsics, DSTs, drop glue, thread-local storage, closure calls, niches, and pointer casts.

## Important APIs and Data Structures

- `Termination` and `#[lang = "start"] start()` provide a minimal executable entry path.
- `SomeTrait`, `NoisyDrop`, `NoisyDropInner`, and `NoisyDropUnsized` exercise trait objects and drop.
- `Unique<T>` and `zeroed<T>()` test unsizing and uninitialized memory operations.
- TLS support uses `#[thread_local] static mut TLS` plus pthread bindings.
- `E1`, `E2`, and `Infallible` exercise niche encoding behavior.

## Control Flow

`start()` optionally prints argv values, calls `main()`, and reports termination. `main()` runs a long sequence of assertions and unsafe probes: libc printing, boxed trait-object creation, bit operations, byte swaps, `size_of_val`, `align_of_val`, `needs_drop`, DST pointer casts, weak extern declarations, closure trait-object coercion, float-to-int saturation, static references, niche behavior checks, extern type pointer casts, and non-JIT TLS validation.

## Dependencies

The file depends on `mini_core`, libc, pthreads, nightly no-core features, thread-local support, extern types, linkage attributes, and target cfgs for architecture-specific size expectations.

## Integration Points

`mini_tests` compiles and runs this binary with arguments `abc` and `bcd`. It is the main runtime validation for the mini-core environment and early GCC backend functionality before std/sysroot tests.

## Risks

The test is broad and can fail for many backend reasons, making localization harder. TLS and pthread sections are disabled for `jit` but otherwise require platform support. Some code is deliberately unreachable or commented because of unsupported features such as weak linkage.

## Test and Build Signals

Signals include successful compilation, native or VM execution returning success, expected printed output including hello/TLS/drop messages, and no assertion-triggered aborts. Architecture-specific assertions for trait-object size must match the target pointer width.
