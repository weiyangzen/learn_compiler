# Research: sources/rust/library/std/src/sys/thread_local/key/unix.rs

## Purpose
This file adapts pthread TLS keys to std's key interface for Unix-like and related targets. It also provides temporary WASI p1 atomics declarations for pthread key APIs not yet present in upstream `libc`.

## Important APIs/Data Structures
`pub type Key = libc::pthread_key_t`. Exported functions are `create`, `set`, cfg-gated `get`, and `destroy`. The WASI submodule declares `pthread_key_create`, `pthread_getspecific`, `pthread_setspecific`, and `pthread_key_delete`.

## Control Flow
`create()` calls `pthread_key_create` and aborts with `rtabort!` if no key is available. `set()` writes the per-thread pointer with `pthread_setspecific`. `get()` reads with `pthread_getspecific` when needed by key-based TLS or tests. `destroy()` deletes the pthread key.

## Dependencies
It depends on `libc`, `crate::mem` for transmuting the optional destructor to the C signature, and shared key module contracts.

## Integration Points
`sys/thread_local/mod.rs` selects this backend for many Unix-like key configurations and pairs it with `racy::LazyKey`. Higher-level OS TLS storage stores heap-allocated `Value<T>` pointers in these keys.

## Risks
The destructor type transmute must match pthread expectations. `get()` is not always exported on native TLS builds outside tests. Debug assertions check return codes but release builds rely on platform correctness.

## Test/Build Signals
`key/tests.rs` covers this backend in supported configurations. Unix std builds also validate the WASI-specific declarations and target cfg combinations.
