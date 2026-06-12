# Research: sources/rust/library/std/src/sys/thread_local/key/windows.rs

## Purpose
This file implements Windows TLS keys for targets without native `target_thread_local`. Because Windows does not provide automatic TLS destructors, this backend tracks destructor-bearing keys in a global list and cooperates with the Windows TLS callback guard.

## Important APIs/Data Structures
`Key` is a `u32` TLS index. `LazyKey` stores an atomic shifted key, optional destructor, linked-list `next`, and Windows `INIT_ONCE`. `DTORS` is an atomic global linked-list head for keys with destructors. Public unsafe functions are `set`, `get`, and `run_dtors`.

## Control Flow
`LazyKey::force()` loads the shifted key or calls `init()`. Destructor-bearing keys initialize through `InitOnceBeginInitialize`, allocate via `TlsAlloc`, register in `DTORS`, then release-store the shifted key and complete the once. Keys without destructors use racy CAS initialization. `run_dtors()` iterates the registered list up to five rounds, clearing non-null TLS values before invoking each destructor.

## Dependencies
It depends on Windows APIs in `crate::sys::c`, atomic types and orderings, `UnsafeCell`, `ptr`, and `crate::sys::thread_local::guard`.

## Integration Points
`guard/windows.rs` calls `run_dtors()` from the loader TLS callback. `os.rs` and `LocalPointer` use `LazyKey` to store per-thread pointers for `thread_local!` and current-thread state.

## Risks
The global destructor list has no unregistration, so key lifetime is effectively process-long. Ordering is subtle: registering a destructor must happen-before publishing the key. Loader-lock execution means destructors that block or spawn can deadlock. The five-pass destructor loop can leak values if TLS destructors keep recreating values.

## Test/Build Signals
Shared `key/tests.rs` exercises key behavior. Windows thread and TLS tests are important because this file underpins `thread_local!`, `thread::current`, and cleanup during thread exit.
