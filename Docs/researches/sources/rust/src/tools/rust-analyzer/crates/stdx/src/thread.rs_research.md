# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/thread.rs

## Purpose
This file wraps thread spawning with explicit rust-analyzer thread intent and join-on-drop semantics. It centralizes thread creation so scheduling priority decisions are explicit.

## Important APIs and Data Structures
It re-exports `ThreadIntent` and `Pool`. `spawn` is a convenience function. `Builder` stores a `ThreadIntent`, `jod_thread::Builder`, and `allow_leak`. `JoinHandle<T>` owns a `jod_thread::JoinHandle<T>`.

## Control Flow
`Builder::spawn` creates a thread that applies the requested intent before running user code. `JoinHandle::join` consumes the wrapper and joins. On drop, handles detach only when `allow_leak` is true; otherwise `jod_thread`'s normal join-on-drop behavior remains in force.

## Dependencies
It depends on local `thread::intent`, `thread::pool`, and `jod-thread`.

## Integration Points
The slow-test support harness uses `stdx::thread::Builder` for the in-memory LSP server. The custom pool uses the same builder and intent model.

## Risks
Dropping a non-leaked join handle can block until the thread exits. `join` panics if called after the handle was taken, though public API prevents normal double-join. All callers must choose an intent.

## Test/Build Signals
Build checks intent application code on all platforms. Runtime tests should verify spawned threads run, join, and detach behavior where intentional.
