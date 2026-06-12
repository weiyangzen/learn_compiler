# Research: sources/rust/library/std/src/sys/thread_local/key/racy.rs

## Purpose
This file implements a lightweight, statically creatable `LazyKey` for TLS key allocation on platforms where keys cannot be allocated at compile time. It deliberately uses racy initialization instead of `OnceLock` to avoid blocking and dependency cycles inside std.

## Important APIs/Data Structures
`LazyKey` stores an atomic key value and an optional destructor. `KEY_SENTVAL` is the uninitialized sentinel, normally zero but adjusted on QNX Neutrino. `LazyKey::new()` constructs the static value, and `LazyKey::force()` returns the initialized platform key.

## Control Flow
`force()` does an acquire load; if the key equals `KEY_SENTVAL`, `lazy_init()` creates a platform key and tries to publish it with `compare_exchange`. If the platform returns the sentinel value, the code allocates a second key and destroys the sentinel one. Losers of the initialization race destroy their newly created key and use the winner's key.

## Dependencies
It depends on `crate::sync::atomic::{Atomic, AtomicUsize, Ordering}` and on sibling platform functions `create` and `destroy` exposed by `sys::thread_local::key`.

## Integration Points
`sys/thread_local/mod.rs` re-exports this `LazyKey` for Unix-like, SGX, Xous, and Motor key backends. Higher-level OS TLS storage and guards rely on `force()` to lazily allocate a key before `get` or `set`.

## Risks
The sentinel workaround is inherently fragile because POSIX can return any valid key value. Racy initialization is only appropriate where missing destructor registration is not possible or separately handled. Key leaks or double-destroy bugs would affect all thread-local values using the backend.

## Test/Build Signals
`key/tests.rs` verifies distinct keys, repeat `force()` stability, per-thread values, and destructor execution. Platform-specific builds also validate the QNX sentinel cfg and backend function signatures.
