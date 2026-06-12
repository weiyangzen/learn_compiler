# Research: sources/rust/library/std/src/sys/thread_local/guard/key.rs

## Purpose
This file provides the generic key-based guard used to make thread-local destructors and `crate::rt::thread_cleanup()` run at thread exit on platforms without a more direct TLS destructor hook. It has separate implementations for native `#[thread_local]` targets and key-based TLS targets.

## Important APIs/Data Structures
The public surface is `enable()`. On native TLS targets it owns a static `LazyKey` named `DTORS` whose destructor calls `destructors::run()` and then runtime cleanup. On non-native TLS targets it owns a static `LazyKey` named `CLEANUP` and uses sentinel pointer values `DEFER` and `RUN` to defer cleanup into a later TLS destructor pass.

## Control Flow
For native TLS, `enable()` forces a key and sets its value to a non-null sentinel so the OS invokes `run` at thread exit. `run` drains the Rust destructor list and then invokes runtime cleanup. For key-based TLS, `enable()` sets `CLEANUP` to `DEFER`; the first destructor invocation rewrites the key to `RUN`, and the next invocation performs cleanup if no runtime TLS destructor reset it back to `DEFER`.

## Dependencies
It depends on `crate::sys::thread_local::key::{LazyKey, set}`, `crate::sys::thread_local::destructors` under native TLS, `crate::ptr`, and `crate::rt::thread_cleanup`.

## Integration Points
`thread::current` and TLS storage destructors call `guard::enable()` to ensure cleanup is scheduled. It integrates with `sys::thread_local::mod.rs`, whose `guard` module selects this implementation as the fallback for many platforms.

## Risks
The non-native path relies on repeated TLS destructor rounds; if the platform stops after one round, cleanup can leak, which the comments explicitly accept. Sentinel pointer values must not be confused with real allocation pointers, and destructor ordering assumptions matter for `thread_cleanup`.

## Test/Build Signals
There are no local tests in this file. Coverage comes from TLS key tests, thread-local destructor tests elsewhere in std, and target-specific builds with and without `target_thread_local`.
