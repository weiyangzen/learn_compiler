# Research: sources/rust/library/std/src/sys/sync/mod.rs

## Purpose
`sys/sync/mod.rs` is the internal aggregation point for platform synchronization primitives used by Rust `std`. It wires together mutexes, condition variables, once primitives, read-write locks, thread parking, and the lazy allocation helper.

## Important APIs/Data Structures
- Declares modules: `condvar`, `mutex`, `once`, `once_box`, `rwlock`, and `thread_parking`.
- Re-exports `Condvar`, `Mutex`, `Once`, `OnceState`, `RwLock`, and `Parker`.
- Keeps `OnceBox` private to this sys-sync layer with `use once_box::OnceBox`.

## Control Flow
There is no runtime behavior. Compilation resolves each child module's own cfg selection, and this module exposes the selected concrete types to the rest of `std`.

## Dependencies
- All sibling synchronization modules in `library/std/src/sys/sync`.
- Target cfg logic inside each child `mod.rs`.

## Integration Points
- Higher-level `std::sync` uses this module as the platform abstraction boundary.
- Backend modules refer to `crate::sys::sync::{Mutex, OnceBox}` for cross-primitive coordination.

## Risks
- Public re-export shape must remain consistent because many internal modules import these names directly.
- `OnceBox` is intentionally not publicly re-exported; changing visibility would alter abstraction boundaries.
- Child backend cfg mismatches can surface here as missing types or incompatible method sets.

## Test/Build Signals
- Full `std` cross-target builds are the main signal.
- Compile failures in `std::sync` usually expose missing or mismatched re-exports from this module.
