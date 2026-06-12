# Research: sources/rustc_codegen_gcc/example/alloc_example.rs

## Purpose
This no-std executable validates allocation support through the custom `alloc_system` crate and libc output. It allocates a boxed string and prints it with `puts`.

## Important APIs/Data Structures
It uses `extern crate alloc`, `extern crate alloc_system`, `Box`, and `alloc_system::System` as the `#[global_allocator]`. Runtime hooks include `panic_handler`, `alloc_error_handler`, `eh_personality`, `_Unwind_Resume`, and C `puts`.

## Control Flow
`main` creates `Box<&str>` containing a nul-terminated message, casts through `*const str` to `*const u8`, calls `puts`, and returns zero. Panic, allocation failure, and unwind-resume paths abort or become unreachable.

## Dependencies
It depends on nightly features `core_intrinsics`, `alloc_error_handler`, and `lang_items`, the local `alloc_system` example library, the Rust `alloc` crate, and libc.

## Integration Points
`build_system/src/test.rs` compiles this in `std_tests` after building `alloc_system.rs`, but only for native host/target because it is noted as not working on m68k.

## Risks
Pointer casts from `&str` to C strings rely on embedded nul termination. The language-item and unwind stubs are intentionally minimal and not general-purpose runtime support.

## Test/Build Signals
The expected runtime signal is successful execution printing `Hello World!`. Build failures indicate allocator, no-std, lang item, or libc-link regressions.
