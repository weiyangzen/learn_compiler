# Research: sources/rust/library/std/src/sys/pal/unix/weak/dlsym.rs

## Purpose
This file implements runtime weak-symbol lookup using `dlsym`, used on non-ELF targets and for selected GNU/Linux symbols where real weak linkage would create undesirable versioned dependencies.

## Important APIs and Data Structures
The `weak!` macro defines a static `DlsymWeak<F>` for a named C function. `DlsymWeak<F>` stores the symbol name, an atomic cached function pointer, and marker data. `get` returns an optional unsafe function pointer.

## Control Flow
The cached pointer starts as address `1`, meaning uninitialized. `get` performs an acquire load, calls `initialize` on the sentinel, returns `None` for null, or transmutes the non-null pointer to `F`. `initialize` calls `libc::dlsym(RTLD_DEFAULT, name)`, stores the result with release ordering, and returns the same optional function pointer.

## Dependencies
The file depends on `CStr`, `c_char`, `c_void`, `FnPtr`, `PhantomData`, atomics, `libc::dlsym`, and pointer helpers.

## Integration Points
`unix/weak/mod.rs` exposes this macro on Apple and as `dlsym` on GNU/Linux. `pidfd.rs` and `time.rs` use weak/dlsym support for optional libc helpers.

## Risks
The declared Rust signature must exactly match the real symbol if present; otherwise calling it is undefined behavior. Runtime dynamic loader semantics are assumed to provide stable symbol availability after lookup.

## Test and Build Signals
The shared `weak/tests.rs` file is included under `#[cfg(test)]` and checks existing and missing symbol lookup.
