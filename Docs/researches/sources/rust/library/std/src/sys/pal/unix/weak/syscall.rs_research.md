# Research: sources/rust/library/std/src/sys/pal/unix/weak/syscall.rs

## Purpose
This file defines a macro for Linux/Android functions that should prefer libc interposition when available but fall back to raw syscalls otherwise.

## Important APIs and Data Structures
The `syscall!` macro generates an unsafe function with the requested signature. Inside, it declares a weak libc symbol with `weak!` and falls back to `libc::syscall(SYS_name, ...)`.

## Control Flow
Generated functions first call `.get()` on the weak symbol. If present, they call the libc function pointer. If missing, they construct the syscall number by concatenating `SYS_` with the function name and invoke `libc::syscall`, casting the result to the declared return type.

## Dependencies
The file depends on `super::weak` and `libc::syscall`.

## Integration Points
Unix code can use this macro for newer libc wrappers while still supporting older libc versions and preserving `LD_PRELOAD` interposition when available.

## Risks
The fallback assumes syscall argument and return types match the declared function. The generated raw syscall cast may lose information if the declared return type is wrong.

## Test and Build Signals
No direct tests exist for this macro. Consumers and platform builds validate expansions.
