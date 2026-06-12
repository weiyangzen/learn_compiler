# Research: sources/rust/library/std/src/thread/join_handle.rs

## Purpose
This file defines the public `JoinHandle<T>` type, the owned permission to join a spawned thread and retrieve its result or panic payload.

## Important APIs/Data Structures
`JoinHandle<T>(JoinInner<'static, T>)` is `Send` and `Sync`. Public methods are `thread()`, `join()`, and `is_finished()`. It implements `AsInner` and `IntoInner` for the platform thread handle and a non-exhaustive `Debug`.

## Control Flow
`thread()` returns the associated `Thread` handle. `join(self)` consumes the handle and delegates to `JoinInner::join()`, which waits on the native thread and takes the packet result. `is_finished()` delegates to `JoinInner::is_finished()`.

## Dependencies
It depends on the thread `Result` alias, `JoinInner`, `Thread`, formatting, and platform thread conversion traits.

## Integration Points
`Builder::spawn` and `thread::spawn` construct `JoinHandle`s. Tests and users use `thread()` to unpark or inspect thread ids. Platform-specific code can extract the underlying native thread through internal traits.

## Risks
Dropping a `JoinHandle` detaches the thread, so resources can remain until thread exit. `is_finished()` is advisory and can become true before TLS destructors finish, though `join()` waits for full native termination. Join failure semantics are tightly documented around panic payloads.

## Test/Build Signals
`thread/tests.rs` covers joining successful and panicking threads, `is_finished`, and unpark via `JoinHandle::thread()`.
