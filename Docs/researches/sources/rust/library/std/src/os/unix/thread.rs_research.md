# Research: sources/rust/library/std/src/os/unix/thread.rs

## Purpose
This file provides Unix-specific access to the underlying `pthread_t` for `std::thread::JoinHandle`.

## Important APIs/Data Structures
`RawPthread` aliases deprecated Unix `raw::pthread_t`. `JoinHandleExt` exposes `as_pthread_t()` for borrowing the raw pthread identifier and `into_pthread_t()` for consuming the join handle and transferring ownership of the raw pthread handle.

## Control Flow
The implementation delegates to `JoinHandle` internals. `as_pthread_t` reads `self.as_inner().id()`, while `into_pthread_t` consumes the handle, unwraps the inner representation, and returns `into_id()`.

## Dependencies
It depends on `crate::thread::JoinHandle`, `crate::sys::{AsInner, IntoInner}`, and the Unix raw `pthread_t` alias.

## Integration Points
This is the low-level escape hatch for Unix libraries that need to call pthread APIs not represented by safe `std::thread`.

## Risks
`into_pthread_t` transfers responsibility to the caller; failing to join or detach can leak thread resources, while using the value after Rust has joined/dropped the thread is invalid. The raw type itself comes through deprecated aliases.

## Test/Build Signals
Signals are Unix thread extension tests and target compilation for platforms where `pthread_t` representation varies. Ownership behavior is mostly API-contract tested rather than directly unit-tested here.
