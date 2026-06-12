# Research: sources/rust/library/std/src/thread/id.rs

## Purpose
This file defines Rust's opaque, non-reused `ThreadId` and the internal id generator.

## Important APIs/Data Structures
`ThreadId(NonZero<u64>)` is `Eq`, `PartialEq`, `Clone`, `Copy`, `Hash`, and `Debug`. Internal `ThreadId::new()` allocates a unique id. `from_u64` reconstructs an id for storage backends where available. Unstable `as_u64()` exposes the opaque numeric value.

## Control Flow
On targets with 64-bit atomics, a static `AtomicU64` counter is incremented with a CAS loop. On targets without 64-bit atomics, a small `AtomicBool` spinlock protects a `SyncUnsafeCell<u64>` counter, using spin loops and eventually `yield_now()`.

## Dependencies
It depends on `NonZero`, atomics, and for fallback paths `SyncUnsafeCell`, `spin_loop`, and `thread::yield_now`.

## Integration Points
`current.rs` stores and retrieves `ThreadId` in TLS. `thread.rs` embeds it in each `Thread`. `main_thread.rs` stores the main thread id. Public `Thread::id()` and unstable `current_id()` expose it.

## Risks
Counter exhaustion panics. The fallback spinlock must avoid allocation and be safe when called from allocator-sensitive paths. Numeric values remain intentionally opaque despite `as_u64`.

## Test/Build Signals
`thread/tests.rs` checks `Option<ThreadId>` niche size and id equality/inequality. Cross-target builds exercise atomic and fallback implementations.
