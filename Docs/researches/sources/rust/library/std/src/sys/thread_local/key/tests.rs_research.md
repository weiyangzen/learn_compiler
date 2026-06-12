# Research: sources/rust/library/std/src/sys/thread_local/key/tests.rs

## Purpose
This file contains shared tests for TLS key backends. It validates that `LazyKey` allocation is stable and distinct, and that destructor-bearing keys drop values when spawned threads exit.

## Important APIs/Data Structures
The tests use `LazyKey`, `get`, and `set` from the selected backend. The destructor test uses `Arc<()>`, `ManuallyDrop`, and a C ABI `destruct` callback that reconstructs an `Arc` from a raw pointer.

## Control Flow
`smoke()` creates two static keys, forces them, checks identity stability and distinctness, then stores and reads sentinel pointer values. `destructors()` stores one `Arc` in the main thread and a cloned `Arc` in a spawned thread; after joining, it checks the strong count to prove the child thread's TLS destructor ran.

## Dependencies
It depends on the key backend selected by `sys/thread_local/mod.rs`, `crate::ptr`, `crate::sync::Arc`, and `crate::thread`.

## Integration Points
The tests are included under backend cfgs that expose `get` in test builds. They provide regression coverage for `racy.rs`, `unix.rs`, `windows.rs`, `sgx.rs`, `xous.rs`, and Motor TLS glue depending on target.

## Risks
The destructor test assumes spawned-thread destructors run before `join()` returns. Backends with known main-thread destructor limitations are not directly tested by the main-thread stored value.

## Test/Build Signals
These are the direct test signals for key backends: `smoke` and `destructors`. Passing them indicates basic key allocation, lookup, setting, and thread-exit destructor semantics work.
