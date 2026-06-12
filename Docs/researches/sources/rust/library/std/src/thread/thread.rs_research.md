# Research: sources/rust/library/std/src/thread/thread.rs

## Purpose
This file defines the public `Thread` handle, including thread identity, naming, parking support, raw handle conversion, and debug formatting.

## Important APIs/Data Structures
Private `ThreadNameString` wraps a null-terminated UTF-8 `CString`. `Inner` stores optional name, `ThreadId`, and pinned `Parker`, with 8-byte alignment. `Thread` holds `Pin<Arc<Inner, System>>`. Public methods include `unpark`, `id`, `name`, unstable `into_raw`, and unsafe `from_raw`; crate methods include `new`, unsafe `park`, unsafe `park_timeout`, and `cname`.

## Control Flow
`Thread::new()` allocates uninitialized `Inner` in the `System` allocator, writes fields, constructs `Parker` in place, then pins the `Arc`. `park` and `park_timeout` call the current thread's parker and are unsafe because the handle must belong to the calling thread. `unpark()` releases the target's parking token. `name()` returns explicit name or `"main"` if the id matches `main_thread`.

## Dependencies
It depends on `ThreadId`, `main_thread`, `System` allocator, `CStr`/`CString`, `Pin`, `Arc`, platform `Parker`, `Duration`, and formatting.

## Integration Points
`current.rs` stores raw `Thread` handles in TLS. `lifecycle.rs` creates `Thread` handles for new threads and sets OS names via `cname()`. `JoinHandle::thread()` exposes references to these handles.

## Risks
Pinned in-place `Parker` initialization is required by platform implementations. Raw conversion APIs can leak or double-free if misused. Thread names reject interior null bytes. `park` safety relies on caller ownership of the target thread.

## Test/Build Signals
Thread tests cover names, ids, unpark/park behavior, raw current-handle usage indirectly, and debug-related API shape through rustdoc examples.
