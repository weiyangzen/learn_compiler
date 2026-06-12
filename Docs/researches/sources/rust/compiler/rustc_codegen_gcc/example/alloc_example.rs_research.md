# Research: sources/rust/compiler/rustc_codegen_gcc/example/alloc_example.rs

## Purpose

`alloc_example.rs` is a `#![no_std]`, `#![no_main]` executable that validates allocation support with the local `alloc_system` allocator crate. It allocates a boxed string and prints it through libc `puts`.

## Important APIs and Data Structures

- `ALLOC: System` is installed as the `#[global_allocator]`.
- `panic_handler`, `alloc_error_handler`, `eh_personality`, and `_Unwind_Resume` provide the runtime items needed for a no-std executable.
- `main()` boxes `"Hello World!\0"` and passes the string pointer to `puts`.

## Control Flow

Startup enters the C ABI `main`, allocates a `Box<&str>`, calls `puts`, and returns `0`. Panic and allocation failure paths abort through `core::intrinsics::abort`.

## Dependencies

The file depends on nightly features `core_intrinsics`, `alloc_error_handler`, and `lang_items`, on `alloc`, on the local `alloc_system` crate, and on libc's `puts`.

## Integration Points

`build_system/src/test.rs` compiles and runs this example as part of `std_tests` on native host-target configurations. It exercises allocator shim generation, libc linking, no-std runtime items, and boxed allocation with the GCC backend.

## Risks

The string pointer cast assumes a null-terminated string literal. This example depends on C library availability and is skipped for some cross targets. Runtime items are intentionally minimal and abort instead of unwinding.

## Test and Build Signals

Signals include successful compilation after `alloc_system.rs` is built, a native run printing `Hello World!`, and process exit code `0`. Failures point at allocator shims, libc linkage, no-std lang items, or basic heap allocation.
