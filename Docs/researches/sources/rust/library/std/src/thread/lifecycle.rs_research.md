# Research: sources/rust/library/std/src/thread/lifecycle.rs

## Purpose
This file contains the internal mechanics for spawning, initializing, running, joining, and communicating results from native threads.

## Important APIs/Data Structures
`spawn_unchecked` is the central internal spawn function. `ThreadInit` carries the `Thread` handle and boxed Rust entry closure to the platform thread. `Packet<'scope, T>` stores optional scope data and the thread result in `UnsafeCell`. `JoinInner<'scope, T>` stores the native thread, public `Thread`, and shared packet.

## Control Flow
`spawn_unchecked()` determines stack size from builder, `RUST_MIN_STACK`, or platform default, creates a `ThreadId` and `Thread`, runs parent-side spawn hooks, allocates a result packet, wraps the user closure in `catch_unwind`, and asks the platform backend to start the thread with `ThreadInit`. `ThreadInit::init()` installs current-thread state and OS name before returning the entry closure. `JoinInner::join()` waits on the native thread and takes the stored result.

## Dependencies
It depends on current-thread setup, `ThreadId`, scoped thread data, spawn hooks, `Thread`, `Arc`, atomics, platform `thread` backend, environment variables, IO, and panic catching.

## Integration Points
`Builder::spawn_unchecked` and `Builder::spawn_scoped` call this function. Platform thread backends receive `ThreadInit`. `scoped.rs` uses `ScopeData` in packets to track running scoped threads and unhandled panics.

## Risks
The lifetime erasure around the boxed closure is unsafe and relies on callers and platform join semantics. The packet result uses `UnsafeCell` and relies on native join for synchronization. Panic payload dropping can itself panic, causing abort. Scope counters must be decremented only after borrowed results are dropped.

## Test/Build Signals
Thread tests cover spawn, join, panic propagation, body move behavior, scoped thread drop ordering, and stack size. Miri-specific tests exercise scoped race behavior.
